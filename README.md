# Rodex

Rodex is an Android tablet-based app that collects, keeps, and exports a lab's animal records, from
the colony through the procedures of an experiment. Records are entered at the bench as the work is
done, eliminating the need for paper records or manual data entry. Each animal has one record that
follows it from start to finish.

## Status

The app is approaching completion and deployment, planned for Feb 2027.

## Why we built it

Handwritten records are hard to search, to compare across animals or to share, and data entry takes
time and can introduce transcription errors. Having a digital record guides the protocol to minimize
missing or incompatible data collection. Rodex solves these common issues at the bench. Every lab
that uses Rodex collects the same Common Data Element fields in the same format, and Rodex prompts
for any missing values before a page is submitted.

## How it works

Rodex follows the lifecycle of animal research studies, starting with the animals. A colony holds
animals that were bred in house, purchased from a vendor, or transferred from another lab. Breeding,
weaning, housing, and health are recorded in the colony, so each animal has a delivery and health
history.

<p align="center">
<img src="screenshots/colony.png" width="820" alt="A colony"><br>
<sub><i>A colony.</i></sub>
</p>

An experiment progresses with animals divided into cohorts, assigned from the colony. Actions are
the work performed on animals within a cohort. The current build has actions that are standard
procedures of neurotrauma research, such as a surgery, an injury, and a post-operative exam. When
you apply an action to a cohort, each animal gets its own page with initial default values, which
are confirmed at the bench during the procedure.

<p align="center">
<img src="screenshots/experiment.png" width="820" alt="An experiment with one cohort and its actions"><br>
<sub><i>An experiment with one cohort and its actions.</i></sub>
</p>

The actions for each animal form its timeline. When the study is done, it exports in the tidy data
format of the Open Data Commons for TBI.

<table>
<tr>
<td align="center"><img src="screenshots/fpi-surgery.png" width="265" alt="Surgery"><br><sub><i>Surgery</i></sub></td>
<td align="center"><img src="screenshots/fpi-injury.png" width="265" alt="Injury"><br><sub><i>Injury</i></sub></td>
<td align="center"><img src="screenshots/post-op.png" width="265" alt="Post-operative exam"><br><sub><i>Post-operative exam</i></sub></td>
</tr>
</table>

## Your data, under your control

Each tablet keeps a full copy of the lab's records, so Rodex can work without a network connection.
When a network connection is available, the devices sync to a folder in the lab's own Google Drive
account. The lab decides who has access and is responsible for data security. The records are not
shared outside of the lab group.

## Want to use Rodex in your lab?

We built Rodex to support our research and would like to share it with the neurotrauma research
community to help standardize how data are collected. We are looking for pilot labs to try it out.
If your lab is interested, add your name and contact through an
[issue](https://github.com/griffiths-dan/RODEX/issues) on this repository. Your feedback will guide
its development.

## Credit

Daniel Griffiths, Neurotrauma and Social Impact research team (PI Jonathan Lifshitz), University of
Michigan.
