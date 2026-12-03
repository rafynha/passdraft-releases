# PassDraft by KoreLabs

Downloads da prévia QUA. Este repositório distribui somente aplicações; o código-fonte do ecossistema KoreDraft permanece privado.

Esta versão liga-se ao ambiente de validação QUA, não a produção. É uma versão de testes: não guarde nela segredos reais.

## Windows x64

Extraia o ZIP antes de executar. Requer Windows 10/11 e Microsoft Edge WebView2 Runtime. Cada ZIP traz `README.txt`, o
programa e `SHA256SUMS.txt`. Assinatura autoassinada de desenvolvimento: o Windows pode mostrar avisos.

- `PassDraft_0.1.5-qua_windows-x64_installer.zip` — SHA-256 `d7c66414d43bb7bd3b6cb69f51ff3a16baa5d498d6f934142da8596fe04f91ac`
- `PassDraft_0.1.5-qua_windows-x64_portable.zip` — SHA-256 `15836c85f8713cc1bbbe430dea3745c27856416ac962ed0a758c514b1eceac1b`

## Linux x64

Pacote para Debian 12 ou derivadas compatíveis, e AppImage portátil (`chmod +x` e abrir). Sem assinatura.
Para continuar com a sessão iniciada é preciso um cofre de senhas do sistema (Secret Service) desbloqueado.

- `PassDraft_0.1.5-qua_amd64.deb` — SHA-256 `761a5cfd717103357cad623b9d4a2128f184868a887591e970530a9a49294852`
- `PassDraft_0.1.5-qua_amd64.AppImage` — SHA-256 `12f0ab75f991207f2ef9d15928eff96efff207b112051de63445ea303abff85b`

## Atualizações

A instalação Windows e o AppImage avisam quando há versão nova e atualizam-se com pacotes assinados
(`updates/qua/latest.json`). O ZIP portátil e o `.deb` continuam manuais.
