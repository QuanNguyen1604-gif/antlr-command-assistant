# ANTLR Command Assistant

🇻🇳 [Bản tiếng Việt](README.vi.md)

A small personal assistant that understands simple English commands such as `show weather vung tau 16/12/2024` or `set pomodoro 25`. Commands are parsed with a context-free grammar written in **ANTLR 4**, turned into a command object by a visitor, and dispatched to calendar, weather and Pomodoro modules. Principles of Programming Languages (PPL) course project.

## Versions in this repository
| Folder | Description |
|---|---|
| `ppl_assistant_refined/` | Main version: CLI chat, single command, Tkinter GUI and tests |
| `Khaku/ppl_assistant_refined Khaku ver/` | Teammate's version: adds a Flask web UI and optional live weather from OpenWeather |

Each folder has its own detailed README (in Vietnamese).

## How to run (main version)
**Requirements:** Python 3.9 or newer.

```bash
cd ppl_assistant_refined
pip install -r requirements.txt
python main.py --chat                                        # interactive chat in the terminal
python main.py --command "show weather vung tau 16/12/2024"  # run one command
python main.py --gui                                         # Tkinter window
python -m pytest -q                                          # run the tests (pip install pytest)
```

## How to run (Khaku version)
```bash
cd "Khaku/ppl_assistant_refined Khaku ver"
pip install -r requirements.txt flask
python main.py --web        # then open http://127.0.0.1:5000
```
Optional live weather: set the `OPENWEATHER_API_KEY` environment variable before starting. Without it, sample data from `data/` is used.

## Example commands
```text
show calendar 30/12/2024
show weather vung tau 16/12/2024
tell weather quang ngai sunny 17/12/2024
set pomodoro 25
start pomodoro
set event 13:30 04/01/2025
```

## How it works
1. `Cfg.g4` defines the command language; ANTLR generates the lexer and parser (already generated in `assistant/generated/`).
2. The input is parsed into a parse tree.
3. A visitor extracts the intent and fields into a `Command`.
4. The response engine dispatches the command to the matching module.
