# Introduction

> Get accurate prayer times from [Al Adhan API](https://aladhan.com/prayer-times-api) to set alarms.

- [Introduction](#introduction)
  - [Features](#features)
  - [Requirements](#requirements)
  - [Installation](#installation)
  - [Configuration](#configuration)
    - [Set the Time Before/After](#set-the-time-beforeafter)
    - [Change Sync Time](#change-sync-time)
    - [Change Calculation Method](#change-calculation-method)
  - [Frequently Asked Questions](#frequently-asked-questions)
  - [Troubleshoot](#troubleshoot)
  - [Contribute](#contribute)
  - [Thanks](#thanks)

## Features

- Gets prayer times from [Al Adhan API](https://aladhan.com/prayer-times-api) for specified location.
- Sets alarms `X` minutes before each prayer times.
- Doesn't need any user interaction after setting up.  

## Requirements

- Android 6+ (for Dismiss Alarm feature)
- Permissions:
  - Display over other apps
  - All files access
  - Battery Optimizations

## Installation

- Download [Islamic Prayer Alarm](https://llamalab.com/automate/community/flows/48534) from Automate community.
- Open and let's edit the flow.

## Configuration

> [!TIP]
>
> By default, this flow will sync at Isha.
> But you can change to any time you want.

- Tap block 4 `HTTP request`.
- Edit `Request URL`.
  - If your country is `UK` and city is `London`, then the code should be like this:
  
    ```diff
    - ... ++ "?city=&country="
    + ... ++ "?city=London&country=UK
    ```

### Set the Time Before/After

> [!TIP]
>
> This is an option for those who want to wake up earlier/ be prepared before Adhaan.

- Tap block `8`: `Alarm add`.
- Edit `900` (15 minutes in seconds) in `Time of day` argument to whatever in seconds.
  - Remove `- 0` if you don't want to set your alarm before Adhaan and want to keep it on time.
  - Replace `-` with `+` and set `900` to whatever time in seconds to add some delay.

### Change Sync Time

> [!TIP]
>
> By default, this flow will sync at Isha.
> But you can change to any time you want.

- Tap block `7`: `Time Await`.
- Edit `times["Isha"]` in Time of day argument:
  - Set `0` **as in seconds** to sync at `12:00 AM`, `43200` to sync at `12:00 PM`.
  - Click `fx` in the Time of day argument field to manually set a specific time.
  - Set `times[Fajr]` to sync at Fajr time. Here are all the keys available:
    - `Fajr`
    - `Dhuhr`
    - `Asr`
    - `Maghrib`
    - `Isha`

### Change Calculation Method

> [!TIP]
>
> By default, this flow will sync at Isha.
> But you can change to any time you want.

- Tap block 4 `HTTP request`.
- Edit `Request URL`.
- Add `?method=` at the end. It should look like this:

  ```diff
  - ... ++ "?city=London&country=UK"
  + ... ++ "?city=London&country=UK?method=4"
  ```

## Frequently Asked Questions

- Can we delete alarms automatically before setting them?
  - There is already a block readily available for you to do that .
  - Disconnect Block `6`'s `DO` and connect that to Block `12` and you're done.

- How to fix some alarms are not being set?
  - Increase delay time of Block `9`.

## Troubleshoot

None available right now. Open an issue [here](https://github.com/rahaaatul/).

## Contribute

- Help improve this documentation by editing the readme file.
- Suggest a feature.

## Thanks

- [Al Adhan](https://aladhan.com/prayer-times-api) for the awesome API.