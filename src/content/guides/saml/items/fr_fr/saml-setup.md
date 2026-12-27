La configuration de l'authentification SAML dans FastComments nécessite à la fois une configuration dans votre tableau de bord d'administration et une configuration chez votre fournisseur d'identité.

### Prérequis

Avant de configurer SAML, assurez-vous d'avoir :

- Le plan FastComments Unlimited ou un plan entreprise personnalisé. Les plans Creators, Flex et Pro n'incluent pas SAML, à l'exception de certains anciens comptes Flex et Pro qui l'ont déjà.
- Un accès administrateur à votre compte FastComments
- Un accès administrateur à votre fournisseur d'identité
- Les métadonnées SAML ou les informations de certificat de votre IdP

### Accès à la configuration SAML

1. Connectez-vous à votre [tableau de bord d'administration FastComments](https://fastcomments.com/auth/my-account)
2. Accédez à **API/SSO Settings** dans la barre latérale gauche
3. Cliquez sur le bouton **SAML Config**

Si vous ne voyez pas le bouton SAML Config, vérifiez que :
- Le forfait de votre compte inclut SAML (Unlimited ou un plan entreprise personnalisé)
- Vous disposez des permissions administrateur
- Votre utilisateur possède les rôles API Admin ou Admin Admin

### Configuration SAML de base

#### Activer l'authentification SAML

1. Cochez la case **Enable SAML Authentication**
2. Cela active SAML pour votre tenant et rend les champs de configuration disponibles

#### Champs obligatoires

**IdP Single Sign-On URL** *(Obligatoire)*
- L'URL vers laquelle les utilisateurs seront redirigés pour l'authentification
- Généralement fournie par votre fournisseur d'identité
- Exemple : `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(Obligatoire)*
- Le certificat public de votre fournisseur d'identité
- Utilisé pour vérifier l'authenticité des réponses SAML
- Doit inclure le certificat complet avec les marqueurs BEGIN/END
- Exemple de format :
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Champs optionnels

**IdP Entity ID / Issuer**
- Identifie votre fournisseur d'identité
- S'il est laissé vide, il correspond par défaut à votre URL FastComments
- Doit correspondre à l'émetteur configuré dans votre IdP

### Configuration avancée

#### Paramètres de sécurité

**Signature Algorithm**
- Par défaut SHA-256 (recommandé)
- Options : SHA-1, SHA-256, SHA-512
- Doit correspondre à la configuration de votre IdP

**Digest Algorithm**
- Par défaut SHA-256 (recommandé)
- Utilisé pour le calcul du condensé dans les réponses SAML
- Doit correspondre à la configuration de votre IdP

**Name ID Format**
- Par défaut au format Email Address
- Détermine le formatage des identifiants utilisateur
- Options courantes : Email Address, Persistent, Transient

#### Chiffrement (Optionnel)

**Private Key for Decryption**
- Nécessaire uniquement si votre IdP chiffre les assertions SAML
- Collez votre clé privée utilisée pour le déchiffrement
- La plupart des déploiements ne nécessitent pas le chiffrement des assertions

### Enregistrement de la configuration

1. Vérifiez l'exactitude de tous les paramètres
2. Cliquez sur **Save SAML Configuration**
3. Le système validera votre configuration
4. En cas de succès, vous verrez un message de confirmation

### Prochaines étapes

Après avoir enregistré votre configuration SAML FastComments :

1. Configurez votre fournisseur d'identité à l'aide des informations du Service Provider
2. Testez le flux d'authentification
3. Configurez les rôles et permissions des utilisateurs selon vos besoins

Les informations du Service Provider nécessaires à la configuration de votre IdP seront affichées une fois SAML activé.