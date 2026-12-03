# PassDraft by KoreLabs

Downloads da prévia QUA. Este repositório distribui somente aplicações; o código-fonte do ecossistema KoreDraft permanece privado.

Esta versão liga-se ao ambiente de validação QUA, não a produção. É uma versão de testes: não guarde nela segredos reais.

## Windows x64

Extraia o ZIP antes de executar. Requer Windows 10/11 e Microsoft Edge WebView2 Runtime. Cada ZIP traz `README.txt`, o
programa e `SHA256SUMS.txt`. Assinatura autoassinada de desenvolvimento: o Windows pode mostrar avisos.

- `PassDraft_0.1.6-qua_windows-x64_installer.zip` — SHA-256 `a8ff2e6e7e5511a5a747bd2a8f07bda8eb3aef175229bbe1f7d1e555690838a8`
- `PassDraft_0.1.6-qua_windows-x64_portable.zip` — SHA-256 `dcb07b69e48c4066ac59e4dd4554208f8cf9dcd39e6d7fdf5a46aea9be12345e`

## Linux x64

Pacote para Debian 12 ou derivadas compatíveis, e AppImage portátil (`chmod +x` e abrir). Sem assinatura.
Para continuar com a sessão iniciada é preciso um cofre de senhas do sistema (Secret Service) desbloqueado.

- `PassDraft_0.1.6-qua_amd64.deb` — SHA-256 `49e010e976652b78533e4c929ad1c77d37c3e37fca65aab29ffa0f111e3fe086`
- `PassDraft_0.1.6-qua_amd64.AppImage` — SHA-256 `833f7ad655e993b72ea3cad337b451d87638138a5fdd086b733e977eb63db81f`

## Atualizações

A instalação Windows e o AppImage avisam quando há versão nova e atualizam-se com pacotes assinados
(`updates/qua/latest.json`). O ZIP portátil e o `.deb` continuam manuais.
