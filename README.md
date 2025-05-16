# BST Dictionary

> Binary Search Tree 기반 사전(Dictionary) 프로그램

## Table of Contents

- [Overview](#overview)
- [Development Environment](#development-environment)
- [Project Structure](#project-structure)
- [Requirements Analysis](#requirements-analysis)
- [Design](#design)
- [Implementation](#implementation)
- [Testing](#testing)
- [Additional Resources](#additional-resources)

---

## Overview

본 프로젝트는 Binary Search Tree(BST) 자료구조를 활용한 사전 프로그램의 분석 및 개선을 목적으로 한다. 기존 코드의 버그 수정, 보안 취약점 해결, 메모리 관리 개선 등을 통해 안정적인 동작을 보장하도록 리팩토링하였다.

## Development Environment

| Category | Specification |
|----------|---------------|
| Language | C (C11 Standard) |
| OS | Ubuntu Linux |
| Editor | Vim |
| Build Tool | GNU Make |

---

## Requirements Analysis

### 1. Source Code Analysis

기존 프로그램의 구조 분석을 선행하여 각 함수의 역할과 호출 관계를 파악하였다.

#### Core Functions

| Function Signature | Description | Usage Context |
|--------------------|-------------|---------------|
| `int compare(element e1, element e2)` | 두 `element` 구조체를 `word` 필드 기준으로 비교. 반환값: `-1` (e1 < e2), `0` (동일), `1` (e1 > e2) | `search()`, `insert_node()`, `delete_node()` |
| `void display(TreeNode *p)` | In-order traversal로 트리 구조를 재귀 출력 | `main()` - 'p' 명령 |
| `TreeNode *search(TreeNode *root, element key)` | BST에서 키 검색. 성공 시 노드 포인터, 실패 시 `NULL` 반환 | `main()` - 's' 명령 |

#### Node Operations

| Function Signature | Description | Usage Context |
|--------------------|-------------|---------------|
| `TreeNode *new_node(element item)` | 힙 메모리에 새 노드 할당 및 초기화 | `insert_node()` 내부 |
| `TreeNode *insert_node(TreeNode *node, element key)` | 재귀적으로 적절한 위치에 노드 삽입 | `main()` - 'i' 명령 |
| `TreeNode *min_value_node(TreeNode *node)` | 서브트리의 최솟값 노드(leftmost) 탐색 | `delete_node()` 내부 |
| `TreeNode *delete_node(TreeNode *root, element key)` | 노드 삭제 및 트리 재구성 (0/1/2 자식 케이스 처리) | `main()` - 'd' 명령 |

#### Utility Functions

| Function Signature | Description | Usage Context |
|--------------------|-------------|---------------|
| `void help()` | 사용 가능한 명령어 목록 출력 (`i`, `d`, `s`, `p`, `q`) | `main()` 루프 시작 시 |
| `int main(void)` | 프로그램 진입점. 명령 입력 루프 및 기능 디스패치 | Entry point |

### 2. Issue Identification
| ID | Issue | Detection Method | Severity |
|----|-------|------------------|----------|
| 1 | `gets()` 사용 | 컴파일 경고 - C11 표준에서 제거된 함수 (Buffer Overflow 취약점) | **Critical** |
| 2 | 중복 단어 처리 누락 | `i 6 7777` 중복 삽입 시 silent fail 발생 | Medium |
| 3 | 검색 결과 오출력 | `s 4` 명령 시 `meaning` 필드 대신 빈 문자열 출력 | High |
| 4 | 삭제 로직 오류 | `d 0` 실행 시 트리 구조 손상 - `if` 분기문 오류 | **Critical** |
| 5 | 메모리 누수 | 동적 할당된 노드 미해제 | High |

---

## Design

### Project Structure

```
bst-dictionary/
├── bst.h        # BST 자료구조 정의 및 함수 프로토타입
├── bst.c        # BST 핵심 알고리즘 구현
├── main.c       # CLI 인터페이스 및 메인 로직
├── Makefile     # 빌드 자동화 스크립트
└── cmd-list.txt # 테스트용 명령어 파일
```

### Module Description

| Module | Responsibility |
|--------|----------------|
| `bst.h` | 구조체 정의 (`element`, `TreeNode`) 및 함수 시그니처 선언 |
| `bst.c` | Insert, Search, Delete, Display, Free 등 BST 핵심 연산 구현 |
| `main.c` | 사용자 입력 파싱, 명령 디스패치, BST 모듈 인터페이스 |
| `Makefile` | 컴파일 옵션 관리 및 빌드 자동화 |

> **Note**: 코드 규모 대비 과도한 모듈화는 아니나, 관심사 분리(Separation of Concerns)를 통해 유지보수성과 테스트 용이성을 확보하였다.

---

## Implementation

### Bug Fix Summary
| Issue | Fix Description | Location |
|-------|-----------------|----------|
| `gets()` 사용 | `fgets()` + `strip_newline()` 으로 대체 | `main.c:27-32`, `main.c:43-44`, `main.c:56-57` |
| 중복 단어 처리 누락 | 삽입 전 `search_node()` 호출하여 중복 검사 추가 | `main.c:34-35` |
| 검색 결과 오출력 | `tmp->key.meaning` 올바르게 참조하도록 수정 | `main.c:60-61` |
| 삭제 로직 오류 | 독립 `if` 문을 `else if` 체인으로 수정 | `bst.c:69-70` |
| 메모리 누수 | `free_tree(root)` 호출 추가 | `main.c:82`, `bst.c:105-111` |

### Code Changes

```c
// Before: Security vulnerability
gets(word);

// After: Safe input handling
fgets(word, sizeof(word), stdin);
strip_newline(word);
```

```c
// Before: Incorrect branch logic
if (root->left == NULL) { ... }
if (root->right == NULL) { ... }  // BUG: Should be else if

// After: Correct branch logic
if (root->left == NULL) { ... }
else if (root->right == NULL) { ... }
```

---

## Testing

테스트는 `cmd-list.txt`를 입력 리다이렉션하여 수행하였다.

```bash
./dic < cmd-list.txt
```

### Test Case 1: Insert Operation

![Insert Test](assets/test-1.png)

- BST 속성에 따라 적절한 위치에 노드 삽입 확인
- 중복 키 삽입 시 오류 메시지 출력 검증

### Test Case 2: Search Operation

![Search Test](assets/test-2.png)

- 존재하는 키 검색 시 올바른 `meaning` 값 반환
- 존재하지 않는 키 검색 시 실패 메시지 출력
- 검색 연산의 비파괴적(non-destructive) 특성 확인

### Test Case 3: Delete Operation

![Delete Test](assets/test-3.png)

- Leaf 노드, 단일 자식 노드, 양쪽 자식 노드 삭제 케이스 검증
- 존재하지 않는 키 삭제 시도 시 원본 트리 무결성 유지

---

## Additional Resources

### Shell Input Redirection

테스트 자동화를 위해 쉘 입력 리다이렉션을 활용하였다.

```bash
./dic < cmd-list.txt
```

이 방식은 테스트 재현성(reproducibility)을 보장하고 회귀 테스트 수행을 용이하게 한다.

### Profiling & Debugging Tools

#### Memory Leak Detection

| Tool | Command | Purpose |
|------|---------|---------|
| AddressSanitizer | `gcc -fsanitize=address -g ...` | 런타임 메모리 오류 탐지 |
| Valgrind | `valgrind --leak-check=full --show-leak-kinds=all ./dic` | 상세 메모리 누수 분석 |

#### Performance Profiling

| Tool | Description |
|------|-------------|
| GNU gprof | 함수별 호출 횟수 및 실행 시간 측정 |

```bash
# Compile with profiling
gcc -pg -o dic main.c bst.c

# Run and generate profile
./dic < cmd-list.txt
gprof dic gmon.out > analysis.txt
```

### SFTP Reference

| Command | Description |
|---------|-------------|
| `pwd` / `lpwd` | 원격/로컬 현재 디렉터리 확인 |
| `ls` / `lls` | 원격/로컬 디렉터리 목록 |
| `cd` / `lcd` | 원격/로컬 디렉터리 이동 |
| `get [-r] <name>` | 원격 → 로컬 파일 전송 |
| `put [-r] <name>` | 로컬 → 원격 파일 전송 |