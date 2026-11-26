---
title: "Vendre une voiture avec le contrat"
icon: "file-signature"
description: "Vends ou donne ta voiture à un autre joueur avec le contrat de vente de véhicule : l'argent, la voiture et ses clés changent de main"
---

Avec l'objet **contrat de vente de véhicule**, un joueur vend une de ses voitures à un autre joueur. Quand l'acheteur signe, l'argent passe d'un compte à l'autre, la voiture devient celle de l'acheteur dans la base de données et les clés changent de main.

## Pour le vendeur

<Steps>
  <Step title="Va vers ta voiture">
    Place-toi à moins de 15 m de la voiture que tu veux vendre. Ce doit être une voiture qui t'appartient.
  </Step>
  <Step title="Utilise le contrat">
    Utilise le **Vehicle transfer contract** (`vehicle_transfer_contract`) depuis ton inventaire. Le **Contrat de vente de véhicule** s'ouvre avec la voiture et sa plaque.
  </Step>
  <Step title="Écris le prix">
    Un nombre entier de dollars. **0** donne la voiture gratuitement.
  </Step>
  <Step title="Choisis l'acheteur">
    Le joueur le plus proche (à moins de 8 m) t'est proposé. Tu peux aussi écrire son **ID du joueur**, ou appuyer sur **Clique sur l'acheteur à l'écran** et cliquer sur lui.
  </Step>
  <Step title="Envoie-le">
    Appuie sur **Signer et envoyer**. Tu lis "Envoyé : tu reçois un message si l'acheteur signe".
  </Step>
</Steps>

L'objet contrat est consommé seulement quand l'acheteur signe.

## Pour l'acheteur

Le contrat s'ouvre sur ton écran avec la voiture, la plaque, le vendeur et le prix.

- **Signer et payer** achète la voiture. L'argent est pris sur ton compte en banque, et la voiture et ses clés deviennent à toi
- **Refuser** annule la vente

<Warning>
  Les copies des clés que l'ancien propriétaire a données à d'autres joueurs marchent encore après la vente. En tant que nouveau propriétaire, ouvre la liste des clés et utilise **Changer la serrure** pour les rendre inutiles. Consulte [Télécommande et liste des clés](/fr/vehicles-keys/guides/remote-and-keys-list#changer-la-serrure).
</Warning>

## Quand la vente échoue

| Message | Pourquoi |
|---|---|
| Aucun véhicule proche | Le vendeur n'est pas près d'une voiture dont il a les clés |
| Cet acheteur a déjà une vente à signer | Attends que l'acheteur signe ou refuse l'autre contrat |
| Vente annulée : pas assez d'argent sur Bank | L'acheteur ne peut pas payer |
| Vente annulée : il te faut un contrat de vente de véhicule | Le vendeur n'a plus l'objet contrat |
| Le vendeur a quitté le serveur : vente annulée | Le vendeur s'est déconnecté avant que l'acheteur signe |

## Pour l'admin

| Où | Option | Ce qu'elle fait |
|---|---|---|
| `/vehiclekeys` > Paramètres | Vehicle transfer contract > Item name | `vehicle_transfer_contract` par défaut |
| `/vehiclekeys` > Paramètres | Discord webhooks > Ventes de véhicules (contrat de vente) | Un log de chaque vente sur Discord |
| `vehicles_keys/integrations/sv_integrations.lua` | `VEHICLE_TRANSFER_ACCOUNT` | Le compte par lequel passe l'argent, `"bank"` par défaut |

L'objet est listé dans [Installation > Items](/fr/vehicles-keys/installation#items).
