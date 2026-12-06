# Rodex

Rodex is a tablet app that keeps a lab's animal records, from the colony through the procedures of
an experiment. Records are entered at the bench as the work is done, so nothing is written on paper
and typed in later. Each animal has one record that follows it from start to finish.

## Status

The app and its source code are not in this repository yet. We are waiting for approval from the
University of Michigan and will upload both once we have it.

## Why we built it

Our lab kept its animal records on paper. Handwritten records are hard to search, compare across
animals or share, and typing them into a spreadsheet takes time and can introduce transcription
errors. Gaps become visible when data are combined: when the preclinical TBI Common Data Element
working groups brought together legacy water maze data from five studies, 35% of the values were
missing [1].

Rodex works on the problem at the bench. Every lab that uses it records the same Common Data
Element fields in the same format, and Rodex prompts for any value still missing before a page is
submitted.

## How it works

Rodex follows the way a study runs, starting with the animals. A colony holds animals that were
bred in house, purchased from a vendor or transferred from another lab. Breeding, weaning, housing
and health are recorded in the colony, so each animal comes to an experiment with its history.

<p align="center">
<img src="screenshots/colony.png" width="820" alt="A colony"><br>
<sub><i>A colony.</i></sub>
</p>

An experiment is divided into cohorts, and animals are assigned to a cohort from the colony. The
work done on a cohort is recorded as actions. An action is a standard procedure of neurotrauma
research, such as a surgery, an injury or a post-operative exam. When you apply an action to a
cohort, each animal gets its own page, which is filled in at the bench during the procedure.

<p align="center">
<img src="screenshots/experiment.png" width="820" alt="An experiment with one cohort and its actions"><br>
<sub><i>An experiment with one cohort and its actions.</i></sub>
</p>

Together, the actions form each animal's timeline. When the study is done, it exports in the
format of the Open Data Commons for TBI.

<table>
<tr>
<td align="center"><img src="screenshots/fpi-surgery.png" width="265" alt="Surgery"><br><sub><i>Surgery</i></sub></td>
<td align="center"><img src="screenshots/fpi-injury.png" width="265" alt="Injury"><br><sub><i>Injury</i></sub></td>
<td align="center"><img src="screenshots/post-op.png" width="265" alt="Post-operative exam"><br><sub><i>Post-operative exam</i></sub></td>
</tr>
</table>

## Your data, under your control

Each tablet and computer keeps a full copy of the lab's records, so Rodex works without a network
connection. When a network connection is available, the devices sync through a folder in the lab's
own Google Drive account. The lab decides who has access and is responsible for the data's
security. The records are not sent to us or to anyone else, and they are shared only when the lab
chooses to export them.

## Want to use Rodex in your lab?

We built Rodex to support our research and would like to share it with the neurotrauma research
community to help standardize how data are collected. We are looking for pilot labs to use it once
it can be shared, and their feedback will guide its development. If your lab is
interested, open an [issue](https://github.com/griffiths-dan/RODEX/issues) on this repository and
we will reply once we have approval.

## Reference

1. LaPlaca MC, Huie JR, Alam HB, et al. Pre-clinical common data elements for traumatic brain
   injury research: progress and use cases. J Neurotrauma. 2021;38:1399-1410.
   [doi:10.1089/neu.2020.7328](https://doi.org/10.1089/neu.2020.7328)

## Credit

Daniel Griffiths, Neurotrauma and Social Impact Lab (PI Jonathan Lifshitz), University of Michigan.
