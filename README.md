# PassDraft by KoreLabs

Downloads da prévia QUA. Este repositório distribui somente aplicações; o código-fonte do ecossistema KoreDraft permanece privado.

Esta versão liga-se ao ambiente de validação QUA, não a produção. É uma versão de testes: não guarde nela segredos reais.

## Windows x64

Extraia o ZIP antes de executar. Requer Windows 10/11 e Microsoft Edge WebView2 Runtime. Cada ZIP traz `README.txt`, o
programa e `SHA256SUMS.txt`. Assinatura autoassinada de desenvolvimento: o Windows pode mostrar avisos.

- `PassDraft_0.1.4-qua_windows-x64_installer.zip` — SHA-256 `068b1abd501a2635c2b4e5db532016198c3aff3cb55f497778cb52fb0dc370e6`
- `PassDraft_0.1.4-qua_windows-x64_portable.zip` — SHA-256 `a14aeef9d33e9282875e18500f87bc5381ece6f9f58c74fd6096afe9970050cc`

## Linux x64

Pacote para Debian 12 ou derivadas compatíveis, e AppImage portátil (`chmod +x` e abrir). Sem assinatura.
Para continuar com a sessão iniciada é preciso um cofre de senhas do sistema (Secret Service) desbloqueado.

- `PassDraft_0.1.4-qua_amd64.deb` — SHA-256 `a92992660956a17c99d233b3ea1e82e57735165107f7986d0a7014f6e069c20c`
- `PassDraft_0.1.4-qua_amd64.AppImage` — SHA-256 `7110ca9b2373c32c4822172c6bc59de1d6c87c2e6b1c51a554915208bf4b2d69`

## Atualizações

A instalação Windows e o AppImage avisam quando há versão nova e atualizam-se com pacotes assinados
(`updates/qua/latest.json`). O ZIP portátil e o `.deb` continuam manuais.
