# blood-task-manager

A command-line task manager written in Blood. Add, list, filter, complete and delete tasks.

    tasks add <title> [-d <description>]
    tasks list [--pending | --completed]
    tasks complete <id>
    tasks delete <id>

Tasks are stored in `tasks.json` in the folder you run the command from.
`add`, `complete` and `delete` wait up to 5 seconds if another command is changing the file.
`list` never waits and needs only read access.

## Text policy

Titles (up to 200 characters) and descriptions (up to 2000) are trimmed, then:

- Refused: control characters, line breaks and text-direction overrides.
- Refused as blank: text with nothing visible, such as only spaces or zero-width characters.
- Kept: invisible characters next to visible ones, because emoji and some scripts need
  them. Two titles can therefore look the same and still differ.

## Requirements

Blood 0.0.27 ([anomalyco/blood](https://github.com/anomalyco/blood)) with Clang 16 or later.
No other packages. Developed and tested on Windows 11 only.

## Build and test

    blood check
    blood test
    blood lint
    blood build tasks.main -o tasks.exe

Or run without building:

    blood run tasks.main -- list

## Limitations

- Tasks cannot be edited or reopened.
- The whole file is read and rewritten on each change, with no size limit.
- Survival of a power cut during a save has not been verified.
