---
title: "FAQ"
description: "Questions fréquemment posées spécifiques à Vehicles Keys."
icon: "circle-question"
---

Cette page contient les FAQ liées **uniquement à ce script**. Pense aussi à consulter la [FAQ commune](/fr/jaksams-scripts/common-faq) pour les autres problèmes.

## Clés et copies

<AccordionGroup>
  <Accordion title="Une clé copiée marche-t-elle encore après Changer la serrure ?">
    Non. **Changer la serrure** rend inutiles toutes les copies de cette voiture : les copies que le propriétaire a données (temporaires et permanentes), les clés en objet et les copies qu'un voleur a faites avec le programmateur de clé. La propre clé du propriétaire continue de marcher.

    Les clés captées avec un relais ne sont pas des copies : elles ne marchent plus toutes seules après les minutes réglées dans **Attaque relais** (10 par défaut).
  </Accordion>

  <Accordion title="Quelles clés marchent encore après un redémarrage du serveur ?">
    | Clé | Après un redémarrage |
    |---|---|
    | Les clés d'une voiture qui t'appartient | Marchent |
    | Copie permanente | Marche, jusqu'à ce que le propriétaire change la serrure |
    | Copie temporaire | Ne marche plus |
    | Clés trouvées dans une voiture | Ne marchent plus |
    | Clés captées avec un relais | Ne marchent plus (elles expirent aussi après quelques minutes) |
    | Copie faite avec le programmateur de clé sur la voiture d'un joueur | Marche, jusqu'à ce que le propriétaire change la serrure |
    | Copie faite avec le programmateur de clé sur une voiture sans propriétaire | Ne marche plus |
  </Accordion>

  <Accordion title="Un joueur peut-il voler la clé d'une voiture qui appartient à quelqu'un ?">
    Pas la clé du propriétaire : les clés des voitures possédées sont toujours virtuelles, aussi avec **Les clés sont des objets d'inventaire** activé. Ce qui peut être volé, c'est une **copie** (une clé en objet), ou un voleur peut faire une nouvelle copie avec le [programmateur de clé](/fr/vehicles-keys/guides/key-cloning). Dans les deux cas, le propriétaire règle le problème avec **Changer la serrure**.
  </Accordion>

  <Accordion title="J'ai vendu ma voiture avec le contrat. Les copies que j'ai données marchent-elles encore ?">
    Oui, jusqu'à ce que le nouveau propriétaire utilise **Changer la serrure** dans sa liste des clés. Dis à tes acheteurs de le faire.
  </Accordion>

  <Accordion title="Les clés sont des objets d'inventaire est activé, mais les clés sont encore virtuelles">
    - Ton inventaire doit garder des données à l'intérieur de l'objet : **jaksam_inventory**, **ox_inventory** ou un **inventaire QBCore**. Avec un autre inventaire, la console du serveur affiche "Keys as items is on, but this inventory keeps no metadata per item"
    - L'objet (`vehicle_key` par défaut) doit exister dans ton inventaire avec le même nom que celui écrit dans **Nom de l'objet clé**
    - Seules les **copies** deviennent des objets. Les clés d'une voiture qui t'appartient restent virtuelles
    - Les clés des garages, des concessions et des autres scripts sont virtuelles : aujourd'hui, aucun export ne donne la clé en objet

    Consulte [Clés en objets d'inventaire](/fr/vehicles-keys/guides/keys-as-items).
  </Accordion>

  <Accordion title="Sur QBCore, toutes mes clés en objet s'empilent">
    Mets l'objet en `unique = true` dans `qb-core/shared/items.lua`. La ligne toute prête est dans [Installation > Items](/fr/vehicles-keys/installation#items).
  </Accordion>
</AccordionGroup>

## Vols

<AccordionGroup>
  <Accordion title="Pourquoi le relais n'attrape pas ma voiture ?">
    L'attaque relais marche seulement sur les voitures **keyless**. Vérifie tous ces points :

    - **Accès sans clé** est activé et la classe de la voiture est cochée dans **Classes de véhicules avec accès sans clé**
    - Le voleur a allumé l'appareil et écoute encore (60 s par défaut). La carte affiche "Voitures keyless à portée"
    - Le voleur est à portée (25 m par défaut) **à la fois** du propriétaire et de la voiture quand le propriétaire la verrouille ou la déverrouille
    - Le propriétaire ne porte pas de **brouilleur de signal**
    - **Les voitures des joueurs peuvent aussi être captées** est activé, si c'est la voiture d'un joueur
    - Il y a assez de policiers en ligne, si tu as réglé **Policiers en ligne nécessaires**
  </Accordion>

  <Accordion title="L'émulateur de clé a ouvert la voiture, mais elle ne démarre pas">
    C'est normal : l'émulateur ouvre seulement les portes. Le voleur doit encore [démarrer la voiture aux fils](/fr/vehicles-keys/guides/hotwire-and-search).
  </Accordion>

  <Accordion title="Comment un propriétaire sait-il qu'un voleur a copié la clé ?">
    Seulement si la voiture a une alarme du niveau choisi dans **Copie de clé > Le propriétaire est prévenu** (niveau 2 ou plus par défaut). Le propriétaire reçoit un message et un repère sur la carte, et la clé dans sa liste des clés indique **copied?** jusqu'à ce qu'il change la serrure.
  </Accordion>

  <Accordion title="Les joueurs ne peuvent pas casser les vitres des voitures des joueurs">
    C'est le réglage par défaut. Active **Les joueurs peuvent casser les vitres des voitures des joueurs** dans les Paramètres, ou choisis le [préréglage de vol](/fr/vehicles-keys/guides/theft-presets) **Serious RP** ou **Hardcore**.
  </Accordion>

  <Accordion title="Les voitures d'un autre script sont verrouillées et les joueurs ne peuvent pas monter">
    **Verrouiller les voitures PNJ garées** peut aussi verrouiller des voitures créées par d'autres scripts. Désactive-le, ou donne les clés de ces voitures depuis ce script avec [Give keys to player ID](/fr/vehicles-keys/server/give-keys-to-player-id).
  </Accordion>
</AccordionGroup>

## Garages et concessions

<AccordionGroup>
  <Accordion title="Un joueur doit démarrer aux fils la voiture qu'il vient d'acheter">
    Consulte [Corriger le court-circuitage d'un véhicule acheté](/fr/vehicles-keys/fix-hotwiring-bought-car) et [Garages et concessions](/fr/vehicles-keys/integrations/garages-and-dealerships).
  </Accordion>

  <Accordion title="Ma propre voiture affiche Temporaire dans la liste des clés et je ne peux pas donner de copies">
    Un garage ou un magasin a envoyé l'ancien event `vehiclekeys:client:SetOwner`, et il a transformé la clé de ta voiture en clé temporaire. Après un redémarrage, elle redevient **À toi**. Pour régler le problème pour de bon, remplace cet event dans le garage : les recettes pour qb-garages, qbx_garages et qb-vehicleshop sont dans [Garages et concessions](/fr/vehicles-keys/integrations/garages-and-dealerships).
  </Accordion>

  <Accordion title="Avertissement de saccades / Performance">
    L'actualisation automatique des voitures possédées est contrôlée par `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES` dans `vehicles_keys/integrations/sv_integrations.lua`. Si ton serveur montre des saccades, vérifie que `USE_OLD_REFRESH_METHOD` est à `false` : l'ancienne méthode est plus lente.

    Si tu désactives l'actualisation automatique, tu devras utiliser les exports de la documentation pour actualiser les véhicules possédés par un joueur (par exemple après qu'il ait acheté un nouveau véhicule dans une boutique). Consulte [Garages et concessions](/fr/vehicles-keys/integrations/garages-and-dealerships).

    <Note>
      L'intégration avec d'autres scripts externes dépend entièrement de toi.
    </Note>
  </Accordion>

  <Accordion title="Impossible d'entrer dans le véhicule">
    Si tu ne peux pas entrer dans un véhicule après avoir détruit sa vitre, cela signifie que tu as encore le script `qb-vehicleskeys` démarré.

    Retire-le pour résoudre le problème.
  </Accordion>
</AccordionGroup>
