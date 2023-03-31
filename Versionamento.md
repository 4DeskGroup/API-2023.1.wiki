# Detalhes sobre o GitHub

## Boas práticas ao usar o GitHub:
- Nunca enviar nada direto para a main;
- Sempre que precisar criar uma nova branch: faça checkout para a main

### copiar um projeto para sua máquina:
```console
git clone link-do-repositorio-do-projeto -b nome-da-branch-que-voce-quer-baixar
```

Caso você queira baixar o projeto de uma branch específica utilize o parâmetro `-b` acompanhado do nome da branch, assim você será mais assertivo(a). Do contrário não precisa usar o parâmetro e o que vem depois.

### Para verificar as modificações que você fez no seu repositório local (que é uma cópia do repositório remoto):
```console
git status
```

No comando acima, tudo que aparecer em vermelho no seu terminal são arquivos modificados por você que não foram comitados (listados para serem enviados para o repositório remoto). Tudo que aparecer em verde são arquivos que você já adicionou à lista.

### Para adicionar arquivos editados localmente à lista de arquivos que serão enviados para o repositório remoto:

Para adicionar um arquivo específico:
```console
git add path-do-arquivo
```

Para adicionar todos os arquivos que você modificiou:
```console
git add --all
```

### Para adicionar um comentário/descrição à lista de arquivos descrevendo o contexto das suas modificações:
```console
git commit -m "seu comentário aqui."
```

### Para subir suas modificações para sua branch:
```console
git push -u origin nome-da-branch-remota-que-receberá-as-modificações
```