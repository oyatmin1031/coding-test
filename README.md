# coding-test

백준과 프로그래머스 풀이 기록이다. 제출 코드는 [BaekjoonHub](https://github.com/BaekjoonHub/BaekjoonHub)가 자동으로 커밋하고, 복습 노트(`NOTE.md`)는 직접 작성한다.

- 📚 [INDEX.md](INDEX.md): 복습 예정, 개인 태그별, 알고리즘별, 난이도별 목록
- 🤖 [AGENTS.md](AGENTS.md): AI 에이전트 규칙 (풀이 코드 금지, 힌트와 리뷰만 허용)

## 작업 흐름

```sh
./new boj 1000        # workspace/boj/1000/ 생성 (Main.java, in1.txt, out1.txt, memo.md)
./run boj 1000        # Java 11로 컴파일하고 모든 예제를 채점
# 사이트에 제출하면 BaekjoonHub가 커밋
git pull --rebase
./note boj 1000       # 문제 폴더에 NOTE.md 생성, memo.md 내용 이동
./scripts/index       # INDEX.md 갱신
git commit -m "note: [BOJ 1000] A+B"
```

프로그래머스는 `boj` 대신 `prg`를 사용한다. `Solution.java`가 제출본이고, `Main.java`는 로컬 테스트용 하네스다.

## 규칙

- `백준/`, `프로그래머스/` 아래 파일은 BaekjoonHub가 관리한다. 직접 추가하는 파일은 `NOTE.md`뿐이다.
- `workspace/`는 커밋하지 않는다.
- 커밋 접두어는 노트에 `note:`, 설정과 스크립트에 `chore:`를 쓴다.
- 에디터는 Zed를 사용한다. 실전과 같은 조건에서 연습하도록 `.zed/settings.json`에서 AI 완성과 Java 언어 서버를 끈다.
