# PR #1 — AI Code Review

- AI: ChatGPT
- Загвар: GPT-6.2
- Огноо: 2026-12-19
- PR: https://github.com/tuvkhuu21-cell/lab15-sqat/pull/1

## Prompt

Calculator.java болон CalculatorTest.java файлуудын
PR diff-ийг correctness, tests, readability, security,
design, process гэсэн зургаан чиглэлээр шалгаж,
сайжруулах санал гарга.

## AI-ийн хариулт

| Чиглэл | Үр дүн |
|---|---|
| Correctness | Үржүүлэх, хуваах үндсэн үйлдлүүд зөв. |
| Tests | 0 хүртвэр, сөрөг хуваагч, exception message шалгалт нэмэх шаардлагатай. |
| Readability | Функц болон тестийн нэршил ойлгомжтой. |
| Security | Өгсөн өөрчлөлтөд нууц мэдээлэл илрээгүй. |
| Design | Функц бүр нэг үндсэн үүрэгтэй. |
| Process | PR тайлбар, commit болон CI зөв. Diff-ийн ихэнх мөр нь нотолгооны лог файлууд юм. |

## AI-ийн санал ба шийдвэр

| Санал | Шийдвэр | Үндэслэл |
|---|---|---|
| 0 хүртвэртэй хуваах тест нэмэх | Accept | Зааг утгыг шалгана. |
| Сөрөг хуваагчтай тест нэмэх | Accept | Сөрөг үр дүнг шалгана. |
| Exception message шалгах | Accept | Спецификацийн шаардлагыг баталгаажуулна. |
| Integer overflow боловсруулах | Reject | Лабын шаардлагад тусгагдаагүй. |

## Self-review

PR дээр хоёр inline comment оруулсан.
Comment боловсруулахдаа AI-ийн саналыг ашигласан.
