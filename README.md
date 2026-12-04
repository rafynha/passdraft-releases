# PassDraft by KoreLabs

Cofre pessoal para senhas, tokens, cartões e acessos SSH. Este repositório distribui somente aplicações; o código-fonte do
ecossistema KoreDraft permanece privado. Página do produto: https://koredraft.com/produtos/passdraft/

Está em fase inicial e ainda não passou por uma revisão de segurança independente. Guarde uma cópia cifrada à parte.

## Windows x64

Extraia o ZIP antes de executar. Requer Windows 10/11 e Microsoft Edge WebView2 Runtime. Cada ZIP traz `README.txt`, o
programa e `SHA256SUMS.txt`. Assinatura autoassinada: o Windows pode mostrar avisos.

- `PassDraft_0.1.9_windows-x64_installer.zip` — SHA-256 `665d4e54cbd7b9d8019d1a05fd12f392bae242bc83054209b2f829edb533d7b5`
- `PassDraft_0.1.9_windows-x64_portable.zip` — SHA-256 `5891f88b66c31ce8af1c0fe44f2dedd423506f99ed341bc2d52ed7dc7291e0f5`

## Linux x64

Pacote para Debian 12 ou derivadas compatíveis, e AppImage portátil (`chmod +x` e abrir). Sem assinatura.
Para continuar com a sessão iniciada é preciso um cofre de senhas do sistema (Secret Service) desbloqueado.

- `PassDraft_0.1.9_amd64.deb` — SHA-256 `f6b6d2cc9a936e33dadff819b237101290dcfda4ee95a715490d5a510c1be745`
- `PassDraft_0.1.9_amd64.AppImage` — SHA-256 `3aaae21230d0e63327c080743b98e889b07cb370218bfb3417dae4932b8c9de7`

## Atualizações

A instalação Windows e o AppImage avisam quando há versão nova e atualizam-se com pacotes assinados. O ZIP portátil
e o `.deb` continuam manuais. As pré-versões com o sufixo `-qua` ligam-se ao ambiente de testes.

## Prévia QUA (ambiente de testes)

PassDraft 0.1.9-qua liga-se ao ambiente de validação QUA, não a produção: não guarde nela segredos reais. Partilha o perfil do
computador com a versão de produção.

- `PassDraft_0.1.9-qua_windows-x64_installer.zip` — SHA-256 `194dc077bb9377ca6fe2e69f40958c71e7b9dfe4bad94055b565a63bfd9f8e35`
- `PassDraft_0.1.9-qua_windows-x64_portable.zip` — SHA-256 `b514d2360d557488fcb21b54d1ff3a507b03be97422ab8ac28ba1f1798ca4551`
- `PassDraft_0.1.9-qua_amd64.deb` — SHA-256 `da09f7ef1c341108e1b7a64056aa1ca65256b06a74eba0ce5cfdd5a94becb9a7`
- `PassDraft_0.1.9-qua_amd64.AppImage` — SHA-256 `9b9cd28d70d0f026c6cc96526500a956d6143316061b7f80a60d5360202f5a02`
