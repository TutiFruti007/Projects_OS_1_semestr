\# Установка и сборка



\## Вариант 1: без установки .NET (готовый exe)



Если вы просто хотите запустить программу — ничего устанавливать не нужно.



1\. Скачайте архив `FinanceApp-win-x64.zip` из раздела

&#x20;  \[Releases](https://github.com/TutiFruti007/Projects\_OS\_1\_semestr/releases).

2\. Распакуйте в любую папку.

3\. Запустите `FinanceApp.exe`.



Требуется только 64-битная Windows. .NET и другие зависимости устанавливать не нужно.



\## Вариант 2: сборка из исходников (нужен .NET SDK)



\### Что нужно

\- .NET SDK 8.0 или новее — скачать с \[dotnet.microsoft.com](https://dotnet.microsoft.com/download)

\- Git



Проверить установку:

```bash

dotnet --version

```



\### Клонирование

```bash

git clone https://github.com/TutiFruti007/Projects\_OS\_1\_semestr.git

cd Projects\_OS\_1\_semestr

```



\### Обычная сборка

```bash

dotnet restore FinanceApp.slnx

dotnet build FinanceApp.slnx

```



\### Запуск

```bash

dotnet run --project FinanceApp

```



\### Сборка exe (без необходимости ставить .NET у пользователя)

```bash

dotnet publish FinanceApp.slnx -c Release -r win-x64 --self-contained true -o ./publish

```



Готовая программа будет в папке `publish` — запускается `FinanceApp.exe`,

.NET на машине пользователя не требуется.



\## Тесты

```bash

dotnet test FinanceApp.slnx

```



