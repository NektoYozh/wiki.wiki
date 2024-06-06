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