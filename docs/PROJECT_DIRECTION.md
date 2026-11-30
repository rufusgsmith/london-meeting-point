# Middle Ground – Revised Project Direction

## Original concept

Our initial idea focused on finding an optimal meeting location for a group of people based on journey times, travel costs and environmental impact.

## Revised direction

We want to shift our focus towards social accessibility, particularly for event organisers, university societies and organised social groups.

Our target demographic falls between small friendship groups and large organised events. We are not targeting small groups of three or four friends, nor large-scale events such as concerts since they will likely have the fund and planning in place.

Instead, we are targeting groups that are large enough for event planning to become a complex problem that benefits from computational methods, but do not necessarily have dedicated organising teams, established venues or large budgets.

Rather than simply finding a convenient midpoint, our primary objective is to maximise the number of members who can realistically attend an event by taking inputs from each attendee.

## Problem statement

Organising an event for a geographically dispersed group involves more than finding a central location. Members have different financial circumstances, transport options, time constraints and accessibility requirements.

A location that is convenient for the majority may unintentionally exclude others. As group size increases, manually accounting for these individual circumstances becomes increasingly difficult.

Middle Ground aims to address this problem through data-driven event planning.

## Proposed functionality

The platform will consist of two main user roles: members and organisers.

### Members

- Join groups through an invitation code.
- Specify their starting locations.
- Set individual travel budgets and maximum journey times.
- Specify transport preferences and accessibility requirements.

### Organisers

- Create and manage groups.
- Specify event dates, times and venue preferences.
- Generate venue recommendations based on members' individual constraints.
- Compare potential venues based on accessibility, journey times, travel costs and other relevant metrics.

### Optimisation

The system will evaluate potential venues and rank them primarily by the proportion of members whose individual travel constraints can be satisfied.

Secondary considerations could include environmental impact, historical fairness across previous events and predicted transport disruption.

## Key question

Where should an organiser host an event to make it accessible to as many members as possible, without placing unreasonable travel burdens on individuals?

