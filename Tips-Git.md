## Panduan Git Ringkas
bagi rekan-rekan yang baru mengenal git, dapat merujuk ke situs [panduan git ringkas](http://rogerdudler.github.io/git-guide/index.id.html)

## Membuat Tampilan Git Log Menjadi Berwarna
> jalankan perintah berikut pada terminal atau git bash
>> ```git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"```

setelah menjalankan perintah tersebut, maka ketika menjalankan perintah ```git log``` tampilannya akan menjadi lebih berwarna

sumber: [a better git log](https://coderwall.com/p/euwpig/a-better-git-log)