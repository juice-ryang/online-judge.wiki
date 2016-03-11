# 테스트케이스?
- [ ] 인/아웃 텍스트 파일 세트 `%d.in.txt` `%d.out.txt`
- [ ] 스페셜 저지를 위한 인/아웃 제너레이터/체커 `%d.py`

# process_capsule?
- 프로그램을 실행시켜
    - no sandbox yet.
- 각 인풋 라인 당, 나와야 할 출력을 검사합니다.
- stdout과 stderr를 구분하지 않습니다.
    - [ ] in/out generater가 필요할 듯.
        - `inoutgen.py prob1.py %d`
        - `inoutgen.py prob1.py %d < in`
        - 얠 통해서 실행하고 in을 입력하면, 해당하는 in과 out을 둘다 기록해주는거지.

# etc
- algospot의 경우, [이미 실행시킨 후 differ에 in/out을 보내네용.](https://github.com/jongman/algospot/blob/master/www/judge/tasks.py#L187)
    - algospot [differs](https://github.com/jongman/algospot/blob/master/www/judge/differs.py)
    - 여기보면 스페셜 저지는 결국 프로그램을 한번 더 돌리네용.