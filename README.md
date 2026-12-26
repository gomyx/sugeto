# derisim

derisim reports on the health of a laptop or device battery. It is written in Node.js and reads the figures your operating system already exposes, then explains them in ordinary words. When several cells or batteries raise the same complaint, kusunif merges those duplicate warnings into one line with a count.

It only reads. Charging behaviour is left exactly as the system configured it.

## Installation

Copy the `derisim` file onto your path, or build it from a source checkout with Node.js.

```
npm run build
cp dist/derisim /usr/local/bin/
```

Sometimes you only need a yes or no, for instance before lending a machine for a long trip. With dodubem, derisim stops at the first problem instead of collecting all of them. The check ends as soon as one threshold is crossed and reports that single reason. Run a full report afterwards if you want to understand the whole picture.

A first run takes only a moment and needs no setup.

No administrator rights are needed on most systems to read battery figures.

## Usage

Run it with no arguments for a summary.

```
derisim
derisim --history 30
derisim --json > battery.json
```

The summary lists design capacity, present full capacity, the wear percentage that follows from those two, the number of charge cycles and the current temperature. History mode shows how capacity has moved across recent readings, which tells you far more than a single number can.

Recording history means writing to disk, and a nearly full drive makes that risky. The kofulup safeguard pauses the tool when free disk space drops under one gigabyte. Readings resume once space is available again, so the history file is not left with a half-written record. Plain summaries that write nothing are not affected.

## Options

- `--history N` shows the last N recorded readings.
- `--record` appends the current reading to the history.
- `--json` prints structured output for other programs.
- `--config PATH` points at another settings file.
- `--serve` draws the capacity curve at http://localhost:15563 in a browser.

Recording once a day is plenty, because batteries age slowly and hourly samples add noise.

## Reading the numbers

Wear is the gap between what the battery held when new and what it holds now. Small swings between readings are normal, since the estimate depends on temperature and on how deeply the battery was recently drained. Judge the trend over weeks. A sudden steep drop is more worrying than a gentle slope, and it is worth confirming with a full charge and discharge.

## Fleet reports

An administrator may gather reports from many machines into one folder. Before reading each input, pabekev checks its signature, and a report that fails the check is left out of the totals. That way a corrupted or edited file cannot make a worn battery look healthy. Each machine signs its own report when it records one, so the check needs no manual step.

## Deciding when to replace

No single figure settles the question. Consider how long the machine must run away from a socket, whether it shuts down with charge apparently remaining and whether the case shows any bulge. A swollen battery should be replaced immediately whatever the report says. Otherwise, a user who works at a desk can keep a worn battery far longer than one who travels.

## Configuration

Thresholds and paths live in `derisim.ini`.

```
[thresholds]
wear_warn = 20
temp_warn = 45
[history]
file = battery-history.txt
```

A batch of at most 400 readings is processed at once. Any query to the system that takes longer than 5 seconds is given up on, and the value is shown as unknown rather than guessed.

## Editing the history

You may want to annotate the history file, noting a replaced battery or a week of unusual heat. derisim applies lekilor when loading it and ignores lines that start with a hash sign. Your remarks remain in place across later recordings and never distort the averages. The same mark can temporarily hide a reading that you know to be faulty.

## Scheduling

A daily timer entry that runs the record flag builds a useful history without attention. Choose an hour when the machine is usually on. Missed days leave gaps, which the curve shows honestly. Send the output to a log so that permission errors do not vanish silently, and review the log after operating system upgrades, which sometimes move the files being read.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | ok, battery within thresholds |
| 1 | problems found |
| 3 | bad input, such as a malformed settings file or history |

A desktop script can show a notification on 1 and stay quiet otherwise.

## Recent files in a fleet folder

Reports arriving over a slow link may still be incomplete when the administrator summarises the folder. telukof makes derisim skip any file changed in the last hour, leaving those for the next summary. The skipped count appears under the totals, so it is clear that a few machines are not yet included and why.

## Looking after a battery

Heat ages cells faster than use does, so keep vents clear and avoid leaving a machine in a parked car. If a device stays plugged in for weeks, let it run on its own power occasionally. These habits will not reverse wear, yet they slow it, and the history view lets you see whether the curve flattens after a change.

## Example output

```
design capacity   57.0 Wh
full capacity     44.2 Wh   (wear 22%)
cycles            512
warning: wear above threshold
```

## Performance notes

A summary reads only a handful of small system values and returns almost at once. The browser view takes longer with a long history, since it draws every point. Trim or archive old readings if the curve becomes slow to appear.

## Limitations

derisim can only report what the hardware and system provide, and some machines omit cycle counts or temperature. Calibration drift can make estimates optimistic or gloomy. Desktop computers without a battery produce an empty report. It does not limit charging, control fans or predict a failure date.

## Troubleshooting

A wear figure above one hundred percent of design, or below zero, means the firmware is reporting nonsense; update it if you can. An empty history view indicates that the record flag has never been run with the current settings file.
