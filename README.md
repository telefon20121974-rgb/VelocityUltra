# VelocityUltra

VelocityTools + VelocityUtils объединённый проект для Velocity и Paper.

## Сборка

GitHub Actions workflow **Build VelocityUltra** собирает Maven reactor на Java 25 и публикует JAR-файлы как workflow artifacts.

Исходный архив проекта должен находиться в корне репозитория под именем `VelocityUltra-source.zip`. Workflow распаковывает его и запускает `mvn -B -ntp clean verify`.

> Сборка будет доступна после добавления исходного архива в репозиторий.
