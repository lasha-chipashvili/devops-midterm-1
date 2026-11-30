# ჩაბარების ფორმა

სახელი, გვარი: ლაშა ჭიპაშვილი
GitHub მომხმარებელი: lasha-chipashvili
რეპოზიტორია: https://github.com/lasha-chipashvili/devops-midterm-1

## Value Stream და DORA მეტრიკები

- `docs/value-stream.md`

## Git workflows

- PR, feature/priority-filter: https://github.com/lasha-chipashvili/devops-midterm-1/pull/1
- PR, feature/due-date: https://github.com/lasha-chipashvili/devops-midterm-1/pull/2


• --force-with-lease უფრო უსაფრთხოა რადგან ის არ აკეთებს push-ს თუ რემოუთ ბრენჩზე არის კომიტი, რომელიც ლოკალზე არ არის. --force გადაწერს რემოუთს და შეიძლება ვიღცის ნამუშევარი წაიშალოს.

• rebase არ უნდა გამოვიყენოთ მაშინ, როცა ამავე ბრენჩზე სხვაც მუშაობს. ვინაიდან rebase კომიტების ისტორიას გადაწერს, ყველას, ვისაც ძველი კომიტები შენარჩუნებული აქვს, კონფლიქტებს შეუქმნის.

• გუნდს მეტად მორეგებოდა (კვირაში 2 განთავსება, დიდი ლოდინი დამტკიცებაზე) trunk-based development : მცირე, ხშირი merge-ები main-ში CI-ით, ხოლო Gitflow-ის გრძელი release ბრენჩები ლოდინს კიდევ გაზრდიდა.

## CI GitHub Actions-ით

- წითელი workflow run:

## ტესტირება და კოდის ხარისხი

- მწვანე workflow run:
- coverage artifact:

## Docker

- PR, docker/hardening:

## CD და rollback

- v1.0.0 workflow run:
- v1.1.0 workflow run:
- v1.1.1 workflow run:
