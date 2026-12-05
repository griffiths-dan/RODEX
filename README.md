# Rodex

Rodex is a tablet app for surgery records and animal records in preclinical rodent research. It
was built in the Neurotrauma and Social Impact Lab at the University of Michigan for traumatic
brain injury studies. A procedure is recorded at the bench as it happens, and the lab's animal
registry and breeding colony are kept in the same place.

## Status

The software and its source code are not in this repository yet. We are waiting for the University
of Michigan to tell us which license Rodex can be released under. Once we have that approval, the
app and the code will be uploaded here.

Until then, this page describes what Rodex does and how a lab works with it. The description
follows the version our lab uses now (1.8, December 2026). No license has been granted for
anything in this repository.

## What Rodex does

- Records are organised as experiments, cohorts and actions. An action is one procedure done to
  the animals of a cohort, and each animal has its own sheet for it.
- The actions are FPI surgery, implant, infusion, FPI injury, weight drop injury, drug
  administration, post-op exam, observation, blood draw and tissue harvest.
- A surgery or injury sheet carries the pre-surgical checklist, weights, anesthesia timers with
  sound, the time of injury and the righting reflex time.
- The app does not offer an action an animal cannot take. An FPI injury needs an FPI surgery
  first, and nothing can be recorded on an animal that has died.
- The registry holds every animal with its cage, strain, genotype, source and sex. For a breeding
  colony it also holds matings, litters and weaning, counts animals against the protocol, and
  lists what is due on the home page: a litter to wean, a breeder to retire, a health issue.
- An animal keeps one identity from the registry into every study it joins, so its colony history,
  health log and procedure records stay joined.
- Every change is logged with who made it, on which device and when. Earlier values are kept.
- Rodex runs on an Android tablet and on a Windows computer. Each device holds a full copy of the
  records and works without a network, which matters in a vivarium. Devices exchange changes
  through a folder on the lab's own Google Drive. There is no Rodex server, and the records stay
  on the lab's devices and the lab's Drive.
- Records export as CSV and Excel files, and as a file laid out to the NIH preclinical Common Data
  Elements for TBI (PRECISE-TBI), so data can be shared between labs.

## Screenshots

These are from the Windows build of version 1.8.55, running on demo data. The tablet app is
built from the same code and has the same pages.

Experiments. An experiment with one cohort open: each button is an action and shows how many
animals have a sheet for it, and the cages of the cohort are listed below.

![An experiment page with a cohort, its actions and its cages](screenshots/experiment.png)

Colony. A breeding cage opened to show its animals, with the alert that applies to each.

![A colony page with one breeding cage open](screenshots/colony.png)

FPI surgery. The tabs across the top are the animals of the cohort by tail number. The sheet
records the pre-surgical observation, induction and surgery anesthesia, baseline weight and the
craniectomy.

![An FPI surgery sheet for one animal](screenshots/fpi-surgery.png)

FPI injury.

![An FPI injury sheet for one animal](screenshots/fpi-injury.png)

Weight drop injury.

![A weight drop injury sheet for one animal](screenshots/weight-drop.png)

## How a lab works with it

1. Sign each device in to the lab's Google account once. A new device then downloads the lab's
   records.
2. Tap your name to start. There are no passwords.
3. Add animals to the registry as they arrive from a vendor, transfer from another lab, or are
   weaned in the colony. Rodex proposes the cages and you can change them.
4. Create an experiment and add a cohort, choosing its animals from the registry.
5. Add an action to the cohort. Rodex lists the animals that can take it.
6. At the bench, each animal has a tab labelled with its tail number. Fill in its sheet as you
   work; the anesthesia timers keep running in the tabs while you move between animals.
7. Press Submit when the sitting is over. Rodex names any required field that is still empty and
   lets you go back or submit as it is.
8. Over the following days, add post-op exams, drug doses and observations as entries on the same
   animals.
9. Export the experiment when you need the data outside the app.

Two people can work in the same action on two devices at once, on different animals.

## What it runs on

Rodex is developed on a Samsung Galaxy Tab A11+ and a Windows laptop. It is written in C++ with
Qt 6.

## Interested in piloting Rodex?

Rodex is in beta. We are looking for pilot labs that would like to use it for their own surgery or
colony records once it can be shared, and tell us what works and what does not. If your lab is
interested, or you would like to help build Rodex, open an
[issue](https://github.com/griffiths-dan/RODEX/issues) on this repository and say which species and
procedures you work with. We will reply when the license is settled.

## Questions

Open an [issue](https://github.com/griffiths-dan/RODEX/issues) on this repository.

## Credit

Daniel Griffiths, Neurotrauma and Social Impact Lab (PI Jonathan Lifshitz), University of Michigan.
