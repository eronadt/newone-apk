# Sertão-Flix APK (NewOne)

Repositório público apenas para distribuição do APK do aplicativo **Sertão-Flix** (`com.newone.p2p1`).

## Download (sempre a versão mais recente)

- Link curto (Downloader AFTVNews): https://sertaoflix.xyz/apk
- GitHub: https://github.com/eronadt/newone-apk/releases/latest/download/NewOne.apk

## Versões

- **v27** (versionName 2.7.0, versionCode 35) — atualização automática em segundo plano: ao aparecer o aviso de nova versão, o APK é baixado sozinho em segundo plano (com progresso no diálogo e limite de ~1,3 MB/s para não atrapalhar o vídeo) e o instalador abre automaticamente ao terminar. Botão "Atualizar agora" abre o instalador se o APK já tiver sido baixado; "Depois" mantém o download e a abertura do instalador.
- **v26** (versionName 2.6.0, versionCode 34) — correção das travadas nos canais ao vivo: reprodução em HLS (`.m3u8`) pelo proxy do painel, reconexão automática ao fim/erro do stream (fullscreen e preview) e buffer de rebuffer maior (5s). Lineup sem SD (1.860 canais).
- **v25** (versionName 2.5.0, versionCode 33) — compatibilidade com o provedor `poupalauncher.alwaysdata.net`: início não trava mais quando `get_vod_streams` sem categoria retorna 500. Lineup ao vivo curada sem SD (1.860 canais).
- **v24** (versionName 2.4.0, versionCode 32) — aba JOGOS restaurada e buffer do preview da TV ajustado.
- **v23** (versionName 2.3.0, versionCode 31) — removido módulo de jogos retrô.
- **v22** (versionName 2.2.0, versionCode 30) — player otimizado e libs comprimidas.
- **v21** (versionName 2.1.0, versionCode 29) — Sertão-Flix, modal de atualização, branding dinâmico.
- **v20** (versionName 2.0.4, versionCode 28) — QR Code de renovação PIX.

> O APK é assinado com a chave Android Debug (`CN=Android Debug`), compatível com as instalações anteriores do app.
