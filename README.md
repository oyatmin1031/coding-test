# coding-test

백준과 프로그래머스 풀이 기록이에요. 제출 코드는 [BaekjoonHub](https://github.com/BaekjoonHub/BaekjoonHub)가 자동으로 커밋하고, 복습 노트(`NOTE.md`)는 직접 써요.

- 📚 [INDEX.md](INDEX.md): 복습 예정, 개인 태그별, 알고리즘별, 난이도별 목록
- 🤖 [AGENTS.md](AGENTS.md): AI 에이전트 규칙 (풀이 코드 금지, 힌트와 리뷰만)

## 작업 흐름

```sh
./new boj 1000        # workspace/boj/1000/ 생성 (Main.java, in1.txt, out1.txt, memo.md)
./run boj 1000        # Java 11로 컴파일하고 모든 예제를 채점
# 사이트에 제출하면 BaekjoonHub가 커밋
git pull --rebase
./note boj 1000       # 문제 폴더에 NOTE.md 생성, memo.md 내용 옮김
./scripts/index       # INDEX.md 갱신
git commit -m "note: [BOJ 1000] A+B"
```

프로그래머스는 `boj` 대신 `prg`를 써요. `Solution.java`가 제출본이고, `Main.java`는 로컬 테스트용 하네스예요.

## 규칙

- `백준/`, `프로그래머스/` 아래 파일은 BaekjoonHub가 관리해요. 직접 추가하는 파일은 `NOTE.md`뿐이에요.
- `workspace/`는 커밋하지 않아요.
- 커밋 접두어: 노트는 `note:`, 설정과 스크립트는 `chore:`
- 에디터: Zed (`.zed/settings.json`에서 AI 완성과 Java 언어 서버를 꺼서 실전처럼 연습해요)
