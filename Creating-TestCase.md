# tcap.py
`python tcap.py --help`
```
Usage: tcap.py [OPTIONS] PROGRAM

Options:
  -j, --json PATH
  --mode [capture|playback|validate]
  --help                          Show this message and exit.
```

## Capture 모드
`python tcap.py test5.py`

테스트용 프로그램 (여기서는 `test5.py`)을 실행시키고, in/out 내용을 전달합니다.

`-j` 나 `--json` 옵션을 붙여, in/out 내용을 json으로 저장합니다.

- [ ] json을 필수로 해야하나?

### Captured JSON Format
```json
[
  [
    null,
    "Width of Square = "
  ],
  [
    "12",
    "12\r\nThickness of Square = "
  ],
  [
    "2",
    "2\r\n"
    "************\r\n"
    "************\r\n"
    "**        **\r\n"
    "**        **\r\n"
    "**        **\r\n"
    "**        **\r\n"
    "**        **\r\n"
    "**        **\r\n"
    "**        **\r\n"
    "**        **\r\n"
    "************\r\n"
    "************\r\n"
    "\r\n"
  ]
]
```
(stdin, stdout+stderr)의 순서대로 누적되어 있습니다.