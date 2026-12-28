---
title: "Chiffrer des fichiers avec PowerShell"
description: "Comment transférer des données sensibles sur un canal non-sécurisé ?"
tags: ["powershell", "pki"]
---

## Contexte

Récemment j'ai dû transférer des données sensibles d'un environnement à un autre, et la seule passerelle disponible était publique. Comme j'essaye en général de travailler proprement, il a fallu chiffrer les données pour éviter que n'importe qui puisse les consulter ou les altérer.

Cet article propose donc deux méthodes :

- Avec un fichier .CER : simple et sécurisée où l'on peut déchiffrer la donnée d'un seul côté
- Avec un fichier .PFX : plus complexe et un peu moins sécurisée où l'on peut déchiffrer des deux côtés

### Composants

Pour avoir la base complète sur le principe de certificat, la meilleure ressource que je connaisse est disponible ici : [What’s a Certificate Anyway \| Michael Waterman](https://michaelwaterman.nl/2026/07/16/whats-a-certificate-anyway/).

Pour cet article, il n'y a besoin de comprendre qu'une notion simple : un certificat est composée d'une paire de clés (publique et privée). La fonction de chacune est la suivante :

- **Privée** qui doit rester confidentielle car elle permet de déchiffrer la donnée
- **Publique** qui n'est pas sensible, peut être accessible à n'importe qui et permet de chiffrer la donnée

Vous pouvez transférer la clé publique par n'importe quel moyen, celle-ci n'étant pas sensible.

Une autre ressource sur le sujet que je peux recommander à n'importe qui est la suivante (tout ne concerne pas le principe de clé privée/clé publique, mais la vidéo vaut le détour) :

<iframe width="560" height="315" src="https://www.youtube.com/embed/U4S-RGNyTJA?si=X7jnV1fJ2U2NbjpL" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Avec un certificat .CER (déchiffrement d'un seul côté)

Cette méthode est la plus simple à mettre en place et la plus sécurisée, puisque votre clé privée reste bien au chaud sur l'ordinateur qui a généré le certificat.

### Création et export du certificat sur PC1

Sur la machine *PC1* et avec l'utilisateur qui va pouvoir déchiffrer la donnée, on va créer un certificat auto-signé de type chiffrement de documents :

```powershell
$splat = @{
    Subject = 'OneWayDocEncryption_PC1'
    Type = 'DocumentEncryptionCert'
    KeyUsage = 'KeyEncipherment', 'DataEncipherment'
    CertStoreLocation = 'Cert:\CurrentUser\My'
}
$cert = New-SelfSignedCertificate @splat
```

La clé privée du certificat restera bien au chaud sur votre profil. Il ne reste donc qu'à exporter la clé publique (celle qui va permettre de chiffrer et qui peut être transportée) avec la commande suivante :

```powershell
Export-Certificate -Cert $cert -FilePath .\OneWay_PC1_pub.cer
```

> Si vous préférez le format PEM (format texte en Base64) pour l'export de la clé publique, vous pouvez le faire très simplement en PowerShell 7.5+ avec la commande suivante : `$cert.ExportCertificatePem()`

### Chiffrement de la donnée sur PC2

Une fois que vous avez transféré votre fichier `OneWay_PC1_pub.cer` (ou son équivalent .PEM) sur le *PC2*, vous pouvez procéder au chiffrement de votre fichier sensible avec la commande suivante :

```powershell
Protect-CmsMessage -Path .\data.csv -To .\OneWay_PC1_pub.cer -OutFile .\data.csv.cms
```

Ici on va protéger le fichier `data.csv`, mais l'idéal est de ne pas avoir le fichier sensible écrit sur le disque (qu'il soit uniquement disponible en mémoire). Pour faire ça, vous pouvez envoyer n'importe quelle commande qui va générer du texte dans `Protect-CmsMessage`. Voici un exemple :

```powershell
$data | ConvertTo-Csv |
Protect-CmsMessage -To .\OneWay_PC1_pub.cer -OutFile .\data.csv.cms
```

> L'extension du fichier chiffré est en .CMS pour *Cryptographic Message Syntax*. C'est un format standard international défini par la norme IETF (RFC 5652) qui permet de chiffrer et déchiffrer du contenu en utilisant la cryptographie à clé publique.

### Déchiffrement de la donnée sur PC1

Une fois votre fichier protégé et enregistré en .CMS, vous pouvez le transférer par n'importe quel moyen (même sur un stockage public) du *PC2* vers le *PC1* qui va pouvoir procéder au déchiffrement avec la clé privée et la commande suivante :

```powershell
Unprotect-CmsMessage -Path .\data.csv.cms |
Set-Content .\data.csv -Encoding UTF8
```

Et voici l'alternative sans écriture de fichier sur le disque :

```powershell
$data = Unprotect-CmsMessage -Path .\data.csv.cms |
ConvertFrom-Csv
```

> Si vous faites tout en mémoire (pas d'écriture de données sensibles sur le disque), n'affichez pas le contenu de vos variables dans la console car celles-ci pourraient être journalisées.

## Avec un certificat .PFX (déchiffrement des deux côtés avec un seul certificat)

Si vous avez une communication bidirectionnelle entre vos deux environnements (envoyer et recevoir de la donnée dans les deux sens), votre meilleure option est de générer un certificat .CER sur *PC1* et *PC2* et de transmettre la clé publique de l'autre. C'est plus simple et plus sécurisé.

Dans mon cas, je ne pouvais que recevoir des fichiers sur un de mes environnements (pas d'envoi possible), j'ai donc dû trouver un contournement. Avec cette méthode, on fait quelques opérations supplémentaires (export et import de la clé privée dans un fichier .PFX sécurisé avec mot de passe) qui vont nous permettre de chiffrer et déchiffrer des deux côtés. L'inconvénient est que la clé privée voyage, donc celle-ci peut être interceptée et volée si votre mot de passe n'est pas assez solide.

### Création du certificat

Depuis *PC1* ou *PC2*, on va faire la demande de certificat avec la combinaison :

- d'un fichier .INF pour indiquer tous les paramètres liés au certificat
- la commande `certreq` qui va créer le certificat auto-signé

Voici le contenu de notre fichier `TwoWayDocEncryption.inf` :

```plaintext
[Version]
Signature = "$Windows NT$"
 
[Strings]
szOID_ENHANCED_KEY_USAGE = "2.5.29.37"
szOID_DOCUMENT_ENCRYPTION = "1.3.6.1.4.1.311.80.1"
 
[NewRequest]
Subject = "CN=TwoWayDocEncryption"
MachineKeySet = false
KeyLength = 4096
KeySpec = AT_KEYEXCHANGE
HashAlgorithm = Sha256
Exportable = true
RequestType = Cert
KeyUsage = "CERT_KEY_ENCIPHERMENT_KEY_USAGE | CERT_DATA_ENCIPHERMENT_KEY_USAGE"
ValidityPeriod = "Years"
ValidityPeriodUnits = "2"
 
[Extensions]
%szOID_ENHANCED_KEY_USAGE% = "{text}%szOID_DOCUMENT_ENCRYPTION%"
```

Et voici la commande pour pouvoir générer le certificat dans le magasin utilisateur :

```powershell
certreq -new TwoWayDocEncryption.inf TwoWayDocEncryption.cer
```

### Export avec la clé privée en PFX

On va maintenant exporter notre clé privée dans un fichier PFX qui sera protégé par un mot de passe :

```powershell
$cert = Get-ChildItem -Path 'Cert:\CurrentUser\My' -DnsName 'TwoWayDocEncryption'
$pwd = Read-Host "PFX password" -AsSecureString
Export-PfxCertificate -Cert $cert -FilePath "TwoWayDocEncryption.pfx" -Password $pwd -CryptoAlgorithmOption AES256_SHA256
```

Une fois exporté, vous pouvez transférer le fichier .PFX vers votre machine distante. Le fichier PFX reste sensible (clé privée oblige), donc si vous pouvez le supprimer de l'espace de transfert après l'avoir réceptionné c'est toujours mieux.

### Import sur l'autre machine

Il reste plus qu'à importer le certificat avec les clés privées et publiques sur la machine distante :

```powershell
$pwd = Read-Host "PFX password" -AsSecureString
Import-PfxCertificate -FilePath "TwoWayDocEncryption.pfx" -Password $pwd -CertStoreLocation Cert:\CurrentUser\My
```

On peut vérifier si l'import du certificat a été réussi avec la commande suivante :

```powershell
Get-ChildItem -Path 'Cert:\CurrentUser\My' -DnsName 'TwoWayDocEncryption'
```

### Chiffrement et déchiffrement

Le fonctionnement va être le même, avec l'utilisation des commandes `Protect-CmsMessage` et `Unprotect-CmsMessage`.

```powershell
$cert = Get-ChildItem -Path 'Cert:\CurrentUser\My' -DnsName 'TwoWayDocEncryption'
"p@ssW0rD to protect" | Protect-CmsMessage -To $cert -OutFile .\password.txt.cms
```

Et le déchiffrement sur la machine distante (après avoir transféré le fichier et importé le PFX) :

```powershell
Unprotect-CmsMessage -Path .\password.txt.cms
```
