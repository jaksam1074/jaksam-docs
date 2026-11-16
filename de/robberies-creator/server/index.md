---
title: "Server"
description: "Server-seitige Events und Funktionen, die in Robberies Creator verfügbar sind."
icon: "server"
---

Diese Seite listet die **server-seitigen** Events und Funktionen auf, die in Robberies Creator verfügbar sind.

<CardGroup cols={2}>
  <Card title="Heist gestartet" icon="play" href="/de/robberies-creator/server/heist-started">
    Wird ausgelöst, wenn ein Heist startet.
  </Card>

  <Card title="Heist abgeschlossen" icon="flag-checkered" href="/de/robberies-creator/server/heist-finished">
    Wird ausgelöst, wenn ein Heist abgeschlossen wird.
  </Card>

  <Card title="Schritt abgeschlossen" icon="circle-check" href="/de/robberies-creator/server/step-completed">
    Wird ausgelöst, wenn ein Schritt eines Heists abgeschlossen wird.
  </Card>

  <Card title="Polizei-Alarm" icon="siren-on" href="/de/robberies-creator/server/police-alerted">
    Wird einmalig server-seitig ausgelöst, wenn die Polizei alarmiert wird.
  </Card>

  <Card title="Schritt erlauben oder verweigern" icon="user-lock" href="/de/robberies-creator/server/can-player-do-heist-step">
    Entscheide aus deinem eigenen Script, wer einen Heist-Schritt nutzen darf, zum Beispiel nur eine Party.
  </Card>
</CardGroup>
