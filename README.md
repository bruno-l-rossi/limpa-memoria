# Limpa Memória 🧹

App Android que sobe suas fotos e vídeos pro Google Drive e libera o espaço no celular.

Ele só apaga do celular o que conferiu, um a um, que está salvo no Drive.

## Como instalar

O app está em teste e ainda não tem arquivo pra baixar. Pra usar, você precisa do [Flutter](https://docs.flutter.dev/get-started/install) 3.47 ou mais novo e de uma [credencial do Google](docs/detalhes-tecnicos.md#configuração-do-google-uma-vez).

1. [Baixe o código aqui](https://github.com/bruno-l-rossi/limpa-memoria/archive/refs/heads/main.zip) e descompacte.
2. Na pasta, rode `flutter build apk --release`.
3. Passe o `app-release.apk` pro celular e instale.

## Como usar

1. Entre com a conta Google e libere o acesso às fotos.
2. Toque em **Liberar espaço**.
3. Escolha o que subir: vídeos grandes, WhatsApp, mais antigos que 1 ano, screenshots ou downloads.
4. Pode fechar o app. O backup continua, e uma notificação mostra o andamento.
5. Toque em **Liberar** e confirme no aviso do Android.

## O que mais dá pra fazer

- **Escolher uma a uma** ou por pasta. Com uma foto marcada, segure e arraste pra marcar várias.
- **Filtrar** fotos, vídeos, o que já está no Drive e o que falta subir.
- **Parar e retomar** sem subir nada de novo.
- **Subir só no wifi**, pra não gastar dados.
- **Apagar pra lixeira** do celular, com 30 dias pra desfazer (Android 11 ou mais novo).
- **Usar no modo escuro.**

## Dúvidas comuns

**Onde ficam os arquivos?** No seu Drive, na pasta "Limpa Memória", separados pela pasta de origem.

**E se não couber no Drive?** O app avisa antes e oferece subir só o que cabe.

**O backup parou com o app fechado.** Veja se **Subir com o app fechado** está ligado em Ajustes. Ao abrir o app, ele continua de onde parou.

**O app vê o resto do meu Drive?** Não. Ele só acessa o que ele mesmo criou. Veja o [rascunho da política de privacidade](docs/PRIVACIDADE.md).

**Achei um problema.** [Conte aqui](https://github.com/bruno-l-rossi/limpa-memoria/issues/new).

---

Quer mexer no código? Veja os [detalhes técnicos](docs/detalhes-tecnicos.md).
