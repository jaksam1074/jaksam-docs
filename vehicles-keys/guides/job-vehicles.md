---
title: "Job vehicles"
icon: "briefcase"
description: "Reserve a plate or a vehicle model to some jobs: they get the keys when they get in, the others can be kicked out"
---

A **job vehicle** is a car reserved to one or more jobs. A player with one of those jobs gets its keys as soon as they get in. You can also keep everybody else out.

## Add a job vehicle

<Steps>
  <Step title="Open the tab">
    Type `/vehiclekeys` and open **Job Vehicles**.
  </Step>
  <Step title="Create it">
    Press **New job vehicle** and choose the **Type**:
    - **Plate**: one car, the one with that plate
    - **Vehicle model**: every car of that model, for example `police`
  </Step>
  <Step title="Choose the jobs">
    Press **Choose jobs** and tick the jobs, and the grades if only some grades should drive it. You can search a job by its name or its label.
  </Step>
  <Step title="Kick out the others (optional)">
    Tick **Kick out players without the job** to keep everybody else out. Tick **Only from the driver seat (passengers can stay)** too if others may ride as passengers.
  </Step>
  <Step title="Save">
    Press **Create**.
  </Step>
</Steps>

Click a job vehicle in the list to change it. **Delete** asks first: after it, nobody gets that vehicle's keys from it any more.

## What players see

| Player | What happens |
|---|---|
| Has one of the jobs | Gets in and drives, the keys arrive by themselves |
| No job, kick on | "You can't enter in this vehicle" and they are taken out |
| No job, kick on, only from the driver seat | They can sit as passengers. In the driver seat they read "You can't drive this vehicle" |
| No job, kick off | Treated like any car without keys: they must [hotwire](/vehicles-keys/guides/hotwire-and-search) it |

The keys given by a job vehicle are temporary: they don't stay after a restart, the player gets them again next time they get in.

## Good to know

- A plate or model can be added only once. A duplicate shows "This plate or model is already a job vehicle"
- Keys of job vehicles can never be copied with the [key programmer](/vehicles-keys/guides/key-cloning)
- Job vehicles need the `baseevents` resource that comes with every FiveM server. Make sure it is started
- [Jobs Creator](https://fivem.jaksam-scripts.com/) garages already give the keys of the vehicles they spawn, nothing to set up
