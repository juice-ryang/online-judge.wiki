# 테스트케이스?
- [ ] 인/아웃 텍스트 파일 세트 `%d.in.txt` `%d.out.txt`
- [ ] 스페셜 저지를 위한 인/아웃 제너레이터/체커 `%d.py`

# process_capsule?
- 프로그램을 실행시켜
    - no sandbox yet.
- 각 인풋 라인 당, 나와야 할 출력을 검사합니다.
- 가져오는 결과물이 stdout과 stderr를 합쳐서 가져옵니다.
- 근데 stdout에 input()으로 받은 stdin도 같이 들어오네요. (화면에 보이니까요.)
    - [ ] terminal capturer(in->out generater)가 필요할 듯. (매번 화면을 드래그 할 순 없잖아?)
        - `inoutgen.py prob1.py %d`
        - `inoutgen.py prob1.py %d < in`
        - 얠 통해서 실행하고 in을 입력하면, 해당하는 in과 out을 둘다 기록해주는거지.

# etc
- algospot의 경우, [이미 실행시킨 후 differ에 in/out을 보내네용.](https://github.com/jongman/algospot/blob/master/www/judge/tasks.py#L187)
    - algospot [differs](https://github.com/jongman/algospot/blob/master/www/judge/differs.py)
    - 여기보면 스페셜 저지는 결국 프로그램을 한번 더 돌리네용.