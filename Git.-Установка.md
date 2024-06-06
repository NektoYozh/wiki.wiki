## Установка
```
sudo apt install git
git --version

git config --global user.name ""
git config --global user.email ""
git config --list

cat ~/.gitconfig
```

## HTTPS

[Создание token'а](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

Account >> Settings >> Developer settings >> Personal access tokens

[Использование хранилища учетных записей](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

```
git config --global credential.helper store
```
После первого использования token в открытом виде сохраняется в

```
cat ~/.git-credentials
```
## SSH

Необходимо
- установить [putty](https://www.putty.org)
- установить [git](https://git-scm.com)
- добавить системную переменную [GIT_SSH](https://git-scm.com/book/ru/v2/Git-изнутри-Переменные-окружения) (ссылка на утилиту, которую будет использовать git при попытке подключиться по ssh)
- сгенерировать открытый и закрытый ключ посредством puttygen
- добавить в профиль на [github'е](https://github.com/settings/keys) открытый ключ
- открыть pagent и добавить в него закрытый ключ
- добавить серверный ключ в системный реестр

```cmd
"C:\Program Files\PuTTY\plink.exe" "git@github.com"
```