# PassDraft by KoreLabs

Cofre pessoal para senhas, tokens, cartões e acessos SSH. Este repositório distribui somente aplicações; o código-fonte do
ecossistema KoreDraft permanece privado. Página do produto: https://koredraft.com/produtos/passdraft/

Está em fase inicial e ainda não passou por uma revisão de segurança independente. Guarde uma cópia cifrada à parte.

## Windows x64

Extraia o ZIP antes de executar. Requer Windows 10/11 e Microsoft Edge WebView2 Runtime. Cada ZIP traz `README.txt`, o
programa e `SHA256SUMS.txt`. Assinatura autoassinada: o Windows pode mostrar avisos.

- `PassDraft_0.1.8_windows-x64_installer.zip` — SHA-256 `082f4a93cc2e891b82a1913285a63a4c53c73386b1d925cfc19b667efa65055b`
- `PassDraft_0.1.8_windows-x64_portable.zip` — SHA-256 `fd76a094159c99c64ecc67e23202d7816fd2bf12779513cb675a8dbfa50201e8`

## Linux x64

Pacote para Debian 12 ou derivadas compatíveis, e AppImage portátil (`chmod +x` e abrir). Sem assinatura.
Para continuar com a sessão iniciada é preciso um cofre de senhas do sistema (Secret Service) desbloqueado.

- `PassDraft_0.1.8_amd64.deb` — SHA-256 `58b8c8ec7f3f1a5c63fbf2ef0714059df0d60a4ff508cef604e3d582de264bbf`
- `PassDraft_0.1.8_amd64.AppImage` — SHA-256 `f13cae9508d237285e685fb535e3d15efecfd0557698ee7e9aedeedf84410477`

## Atualizações

A instalação Windows e o AppImage avisam quando há versão nova e atualizam-se com pacotes assinados. O ZIP portátil
e o `.deb` continuam manuais. As pré-versões com o sufixo `-qua` ligam-se ao ambiente de testes.

## Prévia QUA (ambiente de testes)

PassDraft 0.1.8-qua liga-se ao ambiente de validação QUA, não a produção: não guarde nela segredos reais. Partilha o perfil do
computador com a versão de produção.

- `PassDraft_0.1.8-qua_windows-x64_installer.zip` — SHA-256 `dfd16efb7c9769e34d38b5d2d0981dcca008041ff5aa8bde73107e966f632de8`
- `PassDraft_0.1.8-qua_windows-x64_portable.zip` — SHA-256 `7c822dacbc18eb9c071f3e1325b243dc08b91bddc8f62f8cb9fa6008757dd2e0`
- `PassDraft_0.1.8-qua_amd64.deb` — SHA-256 `3dbcd80d186284880f26c5446659b5c7469f5b269cbaaf5d0cf9d402cd48c538`
- `PassDraft_0.1.8-qua_amd64.AppImage` — SHA-256 `f96db35e272b83e1babde6f9401ac5d51281326db4cb093a33e8a94063297b3f`
