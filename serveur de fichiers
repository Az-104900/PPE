# Contexte

Une équipe de 6 personnes a besoin d'un espace de fichiers partagé avec des permissions différenciées par service.

## Objectifs pédagogiques

- Installer un rôle de serveur de fichiers.
- Créer des dossiers partagés avec permissions par groupe.
- Tester l'accès depuis un poste client.

## Consignes / Étapes
>[!Note]
Prévoir un serveur fichier un autre pour AD et le dernier qui simulera le client qui se connecte.

## Serveur Active Directory

![Capture d'écran 2026-12-15 152016_compressed](https://hackmd.io/_uploads/SJatCpAlml.jpg)
1.Dans le gestionnaire de serveur, appuiez sur  sélectionner "serveur local", appuiez sur le nom en bleu , renommer votre machine par un nom plus parlant, appuiez sur "redémarrer ultérieurement". 
![Capture d’écran 2026-12-09 111521](https://hackmd.io/_uploads/SJC2Sp8eml.png)
2. Aller dans "gérer", choisir l'option comme encadré. Appuiez 2x suivant, cochez "Services de domaine Active Directory" et "serveur DNS", 
![Capture d’écran 2026-12-15 093218_compressed](https://hackmd.io/_uploads/S1SXjOClXg.jpg)
3. Appuiez 3x suivant, cochez l'option qui redémarre le serveur, mettre oui, puis installer.

![image](https://hackmd.io/_uploads/H1gzQORe7l.png)
2. Dans votre serveur AD, aller dans "Afficher les connexions réseau", puis clic droit sur votre carte réseau, aller dans propriétés décocher IPv6, faites un double clic sur IPv4 et modifier à votre convenance.

![image](https://hackmd.io/_uploads/rJw71KAgQe.png)
4. Une fois les changements effectués, vous aurez un triangle jaune qui apparaitra sur le drapeau. Appuiez dessus et faites "Promouvoir ce serveur".
5. Cochez "ajouter une nouvelle forêt" donnez un nom se finissant par .local, puis suivant.
![image](https://hackmd.io/_uploads/B1k6xK0l7g.png)

6. Ajouter un mot de passe, il servira pour restaurer l'AD. Tapez suivant, vous aurez un message concernant le DNS ignorez-le.

![image](https://hackmd.io/_uploads/S1rS-FClml.png)
7. 3x suivant et installer.
 ![image](https://hackmd.io/_uploads/H1I8Z50eQe.png)

9. Quand vous serez au menu utilisateur, mettre votre mot de passe admin habituel.

## Créer des utilisateurs dans l'Active Directory avec PowerShell

```powershell=1
# =========================================================
#  Création de 6 utilisateurs + 3 groupes dans AD labs.local
#  À exécuter dans une console PowerShell **administrateur**
#  sur un contrôleur de domaine (ou avec RSAT installé)
# =========================================================

Import-Module ActiveDirectory

$DomainDN = "DC=labs,DC=local"

# --- 1. Unités d'organisation ---
$OUs = @("Compta", "Devs", "Direction")
foreach ($ou in $OUs) {
    if (-not (Get-ADOrganizationalUnit -Filter "Name -eq '$ou'" -SearchBase $DomainDN)) {
        New-ADOrganizationalUnit -Name $ou -Path $DomainDN
        Write-Host "OU créée : $ou"
    }
}

# --- 2. Groupes de sécurité (globaux) ---
$Groupes = @{
    "Compta"   = "OU=Compta,$DomainDN"
    "Devs"     = "OU=Devs,$DomainDN"
    "Direction"= "OU=Direction,$DomainDN"
}
foreach ($g in $Groupes.Keys) {
    if (-not (Get-ADGroup -Filter "Name -eq '$g'")) {
        New-ADGroup -Name $g -GroupScope Global -GroupCategory Security -Path $Groupes[$g]
        Write-Host "Groupe créé : $g"
    }
}

# --- 3. Utilisateurs ---
# Mot de passe commun 
$Password = ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force

$Users = @(
    @{ Prenom="Marie";    Nom="Dupont";   Sam="mdupont";   Groupe="Compta";    OU="Compta"    },
    @{ Prenom="Paul";     Nom="Martin";   Sam="pmartin";   Groupe="Compta";    OU="Compta"    },
    @{ Prenom="Julie";    Nom="Bernard";  Sam="jbernard";  Groupe="Devs";      OU="Devs"      },
    @{ Prenom="Antoine";  Nom="Petit";    Sam="apetit";    Groupe="Devs";      OU="Devs"      },
    @{ Prenom="Sophie";   Nom="Robert";   Sam="srobert";   Groupe="Direction"; OU="Direction" },
    @{ Prenom="Thomas";   Nom="Richard";  Sam="trichard";  Groupe="Direction"; OU="Direction" }
)

foreach ($u in $Users) {
    $sam     = $u.Sam
    $display = "$($u.Prenom) $($u.Nom)"
    $upn     = "$sam@labs.local"

    if (-not (Get-ADUser -Filter "SamAccountName -eq '$sam'")) {
        New-ADUser -Name $display `
                   -GivenName $u.Prenom `
                   -Surname $u.Nom `
                   -DisplayName $display `
                   -SamAccountName $sam `
                   -UserPrincipalName $upn `
                   -Path "OU=$($u.OU),$DomainDN" `
                   -AccountPassword $Password `
                   -Enabled $true `
                   -ChangePasswordAtLogon $true

        # Ajout au groupe
        Add-ADGroupMember -Identity $u.Groupe -Members $sam
        Write-Host "Utilisateur créé : $display -> groupe $($u.Groupe)"
    } else {
        Write-Host "Utilisateur déjà existant : $sam" -ForegroundColor Yellow
    }
}

Write-Host "`nTerminé ! Vérification :" -ForegroundColor Green
Get-ADUser -Filter * -SearchBase $DomainDN -Properties MemberOf |
    Select-Object DisplayName, SamAccountName, @{N="Groupes";E={$_.MemberOf -join "; "}} |
    Format-Table -AutoSize
```
## Serveur de partage


![image](https://hackmd.io/_uploads/HyB81h8eXl.png)
1. Comme pour installation du premier serveur, aller dans "ajouter des rôles" cochez les options montré.
![FinInstall](https://hackmd.io/_uploads/H1CpAT8x7l.png)
2. Appuiez 2x suivant, oui et installer.

![Capture d’écran 2026-12-10 102747](https://hackmd.io/_uploads/HyUZHg_lXl.png)
3. Aller dans l'onglet Edit de VMware > Virtual Network > Change settings > 1 Select a network > choisir entre Vmnet 1-7 > OK.
Changez votre adresse IP et cochez Host-only. 2 OK.

![image](https://hackmd.io/_uploads/Hya68edgmg.png)
4. À Toutes vos vms vous devez metre le Vmnet que vous avez configurez à l'étape 3.
5. Dans le paramètre de la carte réseau du serveur de fichier ajouter comme DNS, l'IP du serveur AD.

![image](https://hackmd.io/_uploads/rkJfEK_lQx.png)

Désactiver le parfeu pour faciliter plus tard le partage. 

>[!Important]
Dans un vrai environement il faut crée la règle dans le par-feu qui tolère le protocole ICMP.
N'oubliez pas d'installer vmware tools dans vos deux serveurs.

## Créer les dossiers partagés et assigner les permissions

1. Dans le gestionnaire du serveur aller dans "Partages", faites un clic droit, puis appuiez sur "Nouveau partage".

![Capture d'écran 2026-12-14 120620](https://hackmd.io/_uploads/rkoM5Uag7e.png)

2. Choisir le profil rapide.

![image](https://hackmd.io/_uploads/ry669UplXg.png)

3. Si pas de changement appuiez sur suivant, sinon cochez sur "chemin personnalisé".
![image](https://hackmd.io/_uploads/S1Vmj8axQx.png)
4. Dans votre disque principal(ou ailleurs) ajouter votre nouveau dossier ou sélectionner un autre.
![image](https://hackmd.io/_uploads/SkWAs8axmg.png)
5. Si votre partage doit pas être visible dans tout le réseau mettez le signe `"$"` à la fin de votre nommage.

![image](https://hackmd.io/_uploads/SJ1e3UTxQx.png)
6. Cochez la première case.
![image](https://hackmd.io/_uploads/BJO43IaeXx.png)
7. Changez uniquement si vous avez un besoin spécifique.
![Capture d'écran 2026-12-14 130841_compressed](https://hackmd.io/_uploads/HJqi2UTlQe.jpg)

8. Appuiez sur terminer

![image](https://hackmd.io/_uploads/BJP2vVTeQx.png)
9. Faire un clic droit sur le partage que vous avez récement crée et aller dans "ouvrir le partage".

![image](https://hackmd.io/_uploads/r1aMh10gXe.png)
10. Si vous essayez d'ajouter quelque chose vous avez ce genre d'avertissement.

![Capture d’écran 2026-12-14 090108_compressed](https://hackmd.io/_uploads/BkM9aQpeQx.jpg)

11. Pour y remédier, clic droit  dans votre explorateur de fichier > Propriétés > Partage > Partage avancé> Autorisations > Ajouter [Votre compte admin]> Contrôle total > Supprimer Tout le monde 

12. Vous devez crée les autres dossier pour les 6 personnes avec les droits respectifs.

![Capture d’écran 2026-12-15 140452](https://hackmd.io/_uploads/SkvbnnAx7x.png)
12. Dans "propriétés système changer le nom par le nouveau nom de domaine. Pour joindre votre serveur de fichier, vous avez besoin des identifiants de l'admin de l'AD. 
 

![Capture d'écran 2026-12-16 104301_compressed](https://hackmd.io/_uploads/BJNnaRyWmx.jpg)

13. Côter vm cliente pour le joindre au nom de domaine, faites
"`⊞ + I`" > Système > Informations système > Domaine ou groupe. Clic sur modifier et ajouter les identifians de l'admin AD. Votre machine va redémarrer.
![Capture d’écran 2026-12-16 114552_compressed](https://hackmd.io/_uploads/H13g2yl-me.jpg)

14. Veuillez vous connecter avec l'un des utilisateur du domaine.

![image](https://hackmd.io/_uploads/HJREpJlbXl.png)
15.  Si vous n'arrivez pas à vous enregistrer, aller dans outils puis "Utilisateurs et ordinateurs", puis observez ce qui ne va pas.

![Capture d’écran 2026-12-16 122000_compressed](https://hackmd.io/_uploads/SyxxNlx-7e.jpg)


16. Dans la vm utilisateur, mettre le lien du partage dans l'explorateur de fichier. Si vous avez correctement configurer les droits utilisateur, le groupe compta peut modifer et lire leur fichier dans leur dossier.

### Ressources et sources

- [Microsoft Learn — Rôle Serveur de fichiers](https://learn.microsoft.com/fr-fr/windows-server/storage/file-server/file-server-resource-manager)
- [Samba — Documentation](https://www.samba.org/samba/docs/)
- [ICMP — Win11](https://windowsreport.com/windows-11-not-responding-to-ping/)



