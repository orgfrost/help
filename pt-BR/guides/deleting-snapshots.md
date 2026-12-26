# Apagar snapshots

Apague os snapshots de que você não precisa, um a um ou automaticamente, para liberar espaço no seu armazenamento.

> Não dá para desfazer a exclusão de um snapshot. Arquivos que só existem nele se perdem para sempre.

## Apagar um snapshot

Encontre o ID com `frost status --all` e execute:

```sh
frost delete maple-absurd-3f1c
```

O Frost lista o que será apagado, quanto espaço isso libera e tudo o que você precisa saber, como um snapshot que é de outro computador. Depois pergunta:

```text
┌  delete  sftp://me@nas.local/~/frost
│
│  maple-absurd-3f1c  2026-10-08 09:17  2.1 GB
│
│  frees        about 14.2 MB, the data no other snapshot uses
│
│  Delete 1 snapshot? This can't be undone. [y/N]
```

- Você pode indicar vários snapshots de uma vez e digitar só o começo de um ID.
- `latest` e momentos como `yesterday` não funcionam aqui, porque indicam snapshots diferentes de um dia para o outro.
- `--dry-run` mostra o mesmo sem apagar nada, e `--yes` pula a pergunta.

No [navegador de snapshots](#snapshot-browser), destaque um snapshot e pressione `[x]`.

## Quanto espaço isso libera

Os snapshots compartilham blocos, então apagar um só libera os dados que nenhum outro usa. Isso pode ser bem menos do que o tamanho do snapshot. Os outros snapshots continuam completos.

O tamanho que o Frost mostra é uma estimativa antes da compressão. Seu armazenamento pode demorar um pouco para mostrar o espaço como livre.

## Apagar snapshots antigos automaticamente

Diga ao Frost por quantos dias, semanas e meses manter um snapshot:

```sh
frost config set keep.daily 7
frost config set keep.weekly 4
frost config set keep.monthly 12
```

A partir daí, depois de cada backup, o Frost mantém o snapshot mais recente de cada um dos últimos 7 dias, 4 semanas e 12 meses e apaga os outros deste computador. Os três começam em `0`, que mantém tudo.

- Um snapshot fica se qualquer um dos três o mantiver.
- Tudo das últimas 24 horas fica, e o snapshot mais recente também.
- Só contam os dias, semanas e meses que têm um snapshot, então um computador que ficou desligado por um mês não perde o histórico. As semanas começam na segunda-feira.
- Snapshots de pastas diferentes são contados separadamente. Um backup feito com um disco desconectado nunca substitui um completo.
- Os snapshots de outros computadores não são afetados. Configure isso em cada computador.

Para ver quais snapshots o próximo backup apagaria:

```sh
frost backup --dry-run
```

Um backup que falha, ou cuja verificação por amostragem encontra um problema novo, não apaga nada.

## Vários computadores

Qualquer computador que compartilhe o armazenamento pode apagar qualquer snapshot. O Frost avisa quando um deles não é do computador que você está usando. Não é possível apagar enquanto outro computador faz backup, e um backup agendado espera a exclusão terminar.

Atualize o Frost em todos os computadores antes de apagar o primeiro snapshot e deixe terminar qualquer backup em andamento. Depois disso, o Frost v0.1.0 não consegue abrir o armazenamento. Ele mostra "repository format v3 isn't supported by this Frost" até ser atualizado.

## Se uma exclusão parar

Execute o mesmo comando de novo. O snapshot sai da lista primeiro, então um apagado pela metade nunca parece ainda funcionar. Se você não voltar a ele, a próxima exclusão termina o trabalho.

Se o Frost mostrar "the file list of snapshot ... is missing or damaged", ele não consegue saber de quais dados aquele snapshot precisa e por isso não apaga nada. Um snapshot assim não pode mais ser restaurado. Apague-o também, no mesmo comando.
