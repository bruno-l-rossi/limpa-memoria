# Limpa Memória 🧹

App Android que sobe suas fotos e vídeos pro Google Drive e libera o espaço no celular.

Ele só apaga do celular o que conferiu, um a um, que está salvo no Drive.

## Como instalar

O app está em teste e ainda não tem arquivo pra baixar. Pra usar, você precisa do [Flutter](https://docs.flutter.dev/get-started/install) e de uma [credencial do Google](docs/detalhes-tecnicos.md#configuração-do-google-uma-vez).

1. [Baixe o código aqui](https://github.com/bruno-l-rossi/limpa-memoria/archive/refs/heads/main.zip) e descompacte.
2. Na pasta, rode `flutter build apk --release`.
3. Passe o `app-release.apk` pro celular e instale.

## Como usar

1. Entre com a conta Google e libere o acesso às fotos.
2. Toque em **Liberar espaço**.
3. Escolha o que subir: vídeos grandes, WhatsApp, mais antigos que 1 ano ou screenshots.
4. Deixe o celular na tomada com o app aberto até terminar.
5. Toque em **Liberar** e confirme no aviso do Android.

## O que mais dá pra fazer

- **Escolher uma a uma** ou por pasta. Segure a foto pra ver a prévia.
- **Filtrar** o que já está no Drive e o que falta subir.
- **Parar e retomar** sem subir nada de novo.
- **Subir só no wifi**, pra não gastar dados.

## Dúvidas comuns

**Onde ficam os arquivos?** No seu Drive, na pasta "Limpa Memória", separados pela pasta de origem.

**E se não couber no Drive?** O app avisa antes e oferece subir só o que cabe.

**Fechei o app no meio.** Abra de novo. Ele continua de onde parou.

**O app vê o resto do meu Drive?** Não. Ele só acessa o que ele mesmo criou.

**Achei um problema.** [Conte aqui](https://github.com/bruno-l-rossi/limpa-memoria/issues/new).

---

Quer mexer no código? Veja os [detalhes técnicos](docs/detalhes-tecnicos.md).
