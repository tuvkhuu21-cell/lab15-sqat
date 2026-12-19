# Лаборатори №15 — Git workflow, PR review, CI

**Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест  
**Оюутан:** Т.Түвшинтөр  
**Оюутны код:** B190910820  
**Огноо:** 2026-12-19  
**Гүйцэтгэсэн хэлбэр:** Бие даан (solo)

## 1. Зорилго

Git branch, pull request, code review болон тасралтгүй
интеграцийн ажиллагааг бодит төсөл дээр турших.
Checkstyle, JUnit, JaCoCo ашиглан чанарын шалгалт хангаагүй
өөрчлөлтийг үндсэн салбарт нэгтгэхээс хамгаалах.

## 2. Ашигласан орчин

| Хэрэгсэл | Хувилбар |
|---|---|
| Үйлдлийн орчин | Ubuntu, WSL2 |
| Java | OpenJDK 17.0.20.1 |
| Maven | 3.9.12 |
| JUnit | JUnit 5 |
| Checkstyle Maven Plugin | 3.3.1 |
| Checkstyle | 9.3 |
| JaCoCo | 0.8.12 |
| CI | GitHub Actions |
| Хувилбарын удирдлага | Git, GitHub |

Хувилбарын бодит гаралт: [versions.txt](results/versions.txt)

## 3. Эхлэлийн төсөл

Starter төсөлд add болон subtract функц, дөрвөн JUnit тест,
Checkstyle тохиргоо, JaCoCo coverage gate болон GitHub Actions
workflow бэлэн байсан.

Эхлэлийн шалгалт:

```bash
mvn -B verify
```

Үр дүн:

- Tests run: 4
- Failures: 0
- Errors: 0
- Checkstyle violations: 0
- JaCoCo coverage checks: PASS
- BUILD SUCCESS

Нотолгоо: [mvn-verify-start.txt](results/mvn-verify-start.txt)

## 4. Branch protection

GitHub repository дээр Protect main нэртэй идэвхтэй ruleset
үүсгэж үндсэн main салбарыг хамгаалсан.

| Тохиргоо | Утга |
|---|---|
| Ruleset name | Protect main |
| Enforcement | Active |
| Target branch | Default (main) |
| Require a pull request before merging | Enabled |
| Required approvals | 0 (solo) |
| Require status checks to pass | Enabled |
| Required check | build |
| Require branches to be up to date | Enabled |
| Block force pushes | Enabled |
| Restrict deletions | Enabled |
| Bypass list | Empty |

### 4.1. Шууд push хийх туршилт

Main салбар дээр зориуд өөрчлөлт хийж push хийхэд
GitHub repository-ийн дүрмээр хориглогдсон.

Бодит гаралт:

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
! [remote rejected] main -> main (push declined due to repository rule violations)
```

Туршилтын локал commit-ийг origin/main төлөвт буцаасан.
Алдаатай өөрчлөлт үндсэн салбарт ороогүй.

Нотолгоо: [direct-push-rejected.txt](results/direct-push-rejected.txt)

## 5. GitHub Actions CI

Workflow файл:

[.github/workflows/ci.yml](.github/workflows/ci.yml)

CI нь Java 17 ашиглан дараах командыг ажиллуулна.

```bash
mvn -B verify
```

CI-ийн чанарын шалгалтууд:

1. Checkstyle — кодын бичлэгийн дүрэм.
2. JUnit — функцийн ажиллагааны шалгалт.
3. JaCoCo — кодын хамралтын шалгалт.
4. Coverage gate — line coverage хамгийн багадаа 80%.

Аль нэг шалгалт амжилтгүй бол build амжилтгүй болж,
хамгаалагдсан main салбарт PR нэгтгэх боломжгүй болно.

## 6. PR #1 — Multiply болон divide

- Branch: feature/multiply-divide
- PR: https://github.com/tuvkhuu21-cell/lab15-sqat/pull/1
- Merge commit: e10e8f0
- Merge арга: Squash and merge

### 6.1. Хэрэгжүүлсэн функц

| Функц | Үүрэг |
|---|---|
| multiply(int a, int b) | Хоёр бүхэл тоог үржүүлэх |
| divide(int a, int b) | Хоёр бүхэл тоог хуваах |

Divide функцийн хуваагч 0 үед
IllegalArgumentException("0-д хуваах боломжгүй")
үүсгэнэ.

### 6.2. Эхний тестийн үр дүн

Үржүүлэх болон хуваах функцэд зургаан тест нэмсэн.

| Үзүүлэлт | Үр дүн |
|---|---|
| Нийт тест | 10 |
| Failures | 0 |
| Errors | 0 |
| Checkstyle violations | 0 |
| JaCoCo coverage gate | PASS |
| Build | SUCCESS |

Нотолгоо: [mvn-verify-pr1.txt](results/mvn-verify-pr1.txt)

### 6.3. Self-review

Бие даан гүйцэтгэсэн тул PR үүсгэснээс хойш
нэг цагаас дээш хугацаанд хүлээж self-review хийсэн.

Review хийхдээ дараах зургаан чиглэлийг ашигласан.

| Чиглэл | Шалгасан зүйл |
|---|---|
| Correctness | Үндсэн үйлдэл, зааг утга, exception |
| Tests | Assertion, хэвийн болон алдаатай оролт |
| Readability | Нэршил, бүтэц, ойлгомжтой байдал |
| Security | Нууц мэдээлэл болон эрсдэл |
| Design | Функцийн үүрэг, зохион байгуулалт |
| Process | Branch, commit, PR тайлбар, CI |

Checklist: [review-checklist.md](review-checklist.md)

PR дээр хоёр inline comment үүсгэж, AI-ийн саналын
тусламжтайгаар тестийн сайжруулалтыг тодорхойлсон.

| Comment | Шийдвэр | Хэрэгжүүлэлт |
|---|---|---|
| 0 хүртвэр болон сөрөг хуваагчтай тохиолдол | Accept | Хоёр шинэ тест нэмсэн |
| Exception message шалгах | Accept | Алдааны мэдэгдлийг assertEquals-ээр шалгасан |

Хоёр comment-д хариу бичиж conversation-уудыг
resolve хийсэн.

### 6.4. AI review

ChatGPT ашиглан PR diff-ийг зургаан чиглэлээр шалгуулсан.

| AI-ийн санал | Шийдвэр | Үндэслэл |
|---|---|---|
| 0 хүртвэртэй хуваах тест | Accept | Зааг утгыг шалгах |
| Сөрөг хуваагчтай тест | Accept | Сөрөг үр дүнг шалгах |
| Exception message шалгах | Accept | Спецификацийг баталгаажуулах |
| Integer overflow боловсруулах | Reject | Лабын шаардлагад тусгагдаагүй |

AI-ийн санал болон шийдвэрийг PR comment-д
баримтжуулсан.

Дэлгэрэнгүй: [review-ai.md](review-ai.md)

### 6.5. Review-ийн дараах үр дүн

| Үзүүлэлт | Өмнө | Дараа |
|---|---:|---:|
| Тестийн тоо | 10 | 12 |
| Failures | 0 | 0 |
| Errors | 0 | 0 |
| Checkstyle violations | 0 | 0 |
| CI | PASS | PASS |

Нотолгоо:
[mvn-verify-pr1-review.txt](results/mvn-verify-pr1-review.txt)

### 6.6. PR #1 commit түүх

| Commit | Тайлбар | CI |
|---|---|---|
| 99d9e5c | feat: multiply and divide with tests | PASS |
| 42848ae | test: address review feedback and improve division tests | PASS |

Review дуусаж, CI ногоон болсны дараа PR #1-ийг
Squash and merge аргаар main салбарт нэгтгэсэн.

## 7. PR #2 — CI quality gates туршилт

- Branch: feature/percent
- PR: https://github.com/tuvkhuu21-cell/lab15-sqat/pull/2
- Merge commit: 2fcad03
- Merge арга: Merge commit

PR #2-ыг гурван үе шаттайгаар гүйцэтгэсэн.

### 7.1. Нэгдүгээр үе — Checkstyle failure

Багшийн өгсөн зориудаар буруу бичлэгтэй функц:

```java
public double Percent_Of(int a, int b) {
    if (b == 0) return 0;
    return a*100.0/b;
}
```

Илэрсэн зөрчил:

| Дүрэм | Зөрчил | Тоо |
|---|---|---:|
| MethodName | Method-ийн нэр буруу | 1 |
| NeedBraces | if нөхцөлд хаалт дутуу | 1 |
| WhitespaceAround | Операторын зай дутуу | 4 |
| Нийт | | 6 |

Бодит гаралт:

```text
There are 6 errors reported by Checkstyle 9.3
BUILD FAILURE
You have 6 Checkstyle violations.
```

- Commit: 5530881
- GitHub CI: FAIL
- Merge хийх боломжгүй болсон.

Нотолгоо: [pr2-1-checkstyle.txt](results/pr2-1-checkstyle.txt)

### 7.2. Хоёрдугаар үе — JaCoCo failure

Checkstyle зөрчлийг зассан боловч тест нэмээгүй.

```java
public double percentOf(int a, int b) {
    if (b == 0) {
        return 0;
    }
    return a * 100.0 / b;
}
```

Үр дүн:

- Checkstyle violations: 0
- Tests run: 12
- Failures: 0
- Line coverage: 70%
- Required minimum: 80%
- BUILD FAILURE

Бодит гаралт:

```text
Rule violated for bundle lab15-review-ci:
lines covered ratio is 0.70, but expected minimum is 0.80
```

- Commit: d642f8f
- GitHub CI: FAIL
- Merge хийх боломжгүй хэвээр байсан.

Нотолгоо: [pr2-2-coverage.txt](results/pr2-2-coverage.txt)

### 7.3. Гуравдугаар үе — Green CI

Percent функцэд гурван шинэ тест нэмсэн.

| Тест | Оролт | Хүлээгдэх үр дүн |
|---|---|---|
| percentOfBasic | 25, 100 | 25.0 |
| percentOfFractionalResult | 1, 3 | 100.0 / 3 |
| percentOfZeroDivisor | 10, 0 | 0.0 |

Үр дүн:

- Tests run: 15
- Failures: 0
- Errors: 0
- Checkstyle violations: 0
- All coverage checks have been met.
- BUILD SUCCESS

Commit: 3231612

Нотолгоо: [pr2-3-green.txt](results/pr2-3-green.txt)

### 7.4. Гурван үе шатны харьцуулалт

| Commit | Checkstyle | JUnit | JaCoCo | CI |
|---|---|---|---|---|
| 5530881 | FAIL: 6 | Ажиллаагүй | Ажиллаагүй | FAIL |
| d642f8f | PASS | 12 passed | FAIL: 70% | FAIL |
| 3231612 | PASS | 15 passed | PASS | PASS |

Эхний үе шатанд Checkstyle дээр build зогссон.
Хоёрдугаар үе шатанд JUnit тестүүд тэнцсэн боловч
JaCoCo coverage gate дээр build амжилтгүй болсон.
Гуравдугаар үе шатанд бүх шалгалт тэнцсэн.

### 7.5. PR #2 Review

PR #2 дээр хоёр inline comment оруулсан.

- Хуваагч 0 үед 0 буцаах нөхцөлийг тестээр
  баталгаажуулсан эсэхийг шалгасан.
- Бутархай үр дүнг delta ашиглан шалгасан
  assertion-ийг хянасан.

Гурван үе шатны CI үр дүнгийн дүгнэлтийг review-д
бичиж, conversation-уудыг resolve хийсэн.

CI ногоон болсны дараа PR #2-ыг энгийн merge commit
аргаар нэгтгэж гурван commit-ийн түүхийг хадгалсан.

## 8. Эцсийн шалгалт

```bash
mvn -B clean verify
```

Бодит гаралт:

```text
You have 0 Checkstyle violations.
Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
All coverage checks have been met.
BUILD SUCCESS
```

Нотолгоо: [mvn-verify-final.txt](results/mvn-verify-final.txt)

### 8.1. JaCoCo эцсийн хамралт

Доорх тоонуудыг target/site/jacoco/jacoco.xml
файлын counter утгуудаас авсан.

| Хэмжүүр | Хамрагдсан | Хамрагдаагүй | Хамралт |
|---|---:|---:|---:|
| Instruction | 38 | 0 | 100% |
| Branch | 4 | 0 | 100% |
| Line | 10 | 0 | 100% |
| Complexity | 8 | 0 | 100% |
| Method | 6 | 0 | 100% |
| Class | 1 | 0 | 100% |

## 9. Git workflow

Ашигласан салбарууд:

- main
- feature/multiply-divide
- feature/percent
- docs/report

Main салбарт өөрчлөлтийг шууд push хийхгүй,
тусдаа branch дээр commit үүсгэж PR-аар нэгтгэсэн.

PR #1 болон PR #2-ын feature branch-уудыг хадгалсан.
Force push ашиглаагүй.

Git түүхийг шалгах:

```bash
git log --oneline --graph --all
```

Тайланг docs/report салбар дээр бэлтгэж,
хамгаалагдсан main салбарт PR-аар нэгтгэнэ.

## 10. Төслийг ажиллуулах заавар

Шаардлагатай орчин: Java 17, Maven, Git.

```bash
git clone https://github.com/tuvkhuu21-cell/lab15-sqat.git
cd lab15-sqat
mvn -B clean verify
```

JaCoCo HTML тайлан:

```text
target/site/jacoco/index.html
```

## 11. Нотолгооны файлууд

| Файл | Зорилго |
|---|---|
| results/versions.txt | Ашигласан хэрэгслийн хувилбар |
| results/mvn-verify-start.txt | Эхлэлийн шалгалт |
| results/direct-push-rejected.txt | Branch protection нотолгоо |
| results/mvn-verify-pr1.txt | PR #1 эхний шалгалт |
| results/mvn-verify-pr1-review.txt | Review-ийн дараах шалгалт |
| results/pr2-1-checkstyle.txt | Checkstyle failure |
| results/pr2-2-coverage.txt | JaCoCo failure |
| results/pr2-3-green.txt | Эцсийн ногоон CI-ийн локал шалгалт |
| results/mvn-verify-final.txt | Цэвэр build-ийн эцсийн үр дүн |
| review-ai.md | AI review, санал ба шийдвэр |
| review-checklist.md | Code review checklist |

Build-ийн түр файлуудыг .gitignore ашиглан
репозиторид оруулаагүй.

## 12. Дүгнэлт

Энэхүү лабораторийн ажлаар Git branch болон pull request
ашиглан кодын өөрчлөлтийг зохион байгуулж сурсан.
Branch protection нь үндсэн салбарт зөвшөөрөлгүй шууд
push хийхээс хамгаалж байгааг туршилтаар баталгаажуулсан.
Code review нь код ажиллаж байсан ч тестийг сайжруулах
боломж байгааг харуулсан.
Checkstyle нь кодын бичлэгийн дүрмийн зөрчлийг илрүүлсэн.
JUnit бүх тест амжилттай байсан ч JaCoCo-ийн хамралтын
шаардлага хангагдахгүй байж болохыг ажигласан.
AI-ийн саналыг шууд хэрэгжүүлэхээс өмнө шаардлагатай
харьцуулж зөвшөөрөх эсвэл татгалзах нь чухал юм.
Эцэст нь 15 тест амжилттай болж, line болон branch
coverage 100 хувьд хүрсэн.
