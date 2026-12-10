# Treino Pro — versão completa inicial

Aplicativo pessoal para organizar e acompanhar a evolução no Free Fire pelo mobilador (teclado e mouse), com acompanhamento separado de digitação.

## Funcionalidades
- Painel com nível, XP, tempo total, sessões, sequência de dias e metas de hoje.
- Cronômetro com iniciar, pausar e finalizar.
- Registro manual de treinos anteriores, com data e observação.
- Histórico filtrável por atividade.
- Rotina sugerida de prática de mobilador.
- Missões diárias, semanais e especiais, com recompensas resgatáveis uma vez por período.
- Conquistas e medalhas desbloqueadas por progresso.
- Calendário mensal de dias ativos.
- Estatísticas, gráficos simples e distribuição de tempo por atividade.
- Perfil com nome, nível, XP, horas e medalhas.
- Metas editáveis, efeitos sonoros sintetizados, animações e vibração quando suportada.
- Salvamento local, funcionamento offline após carregar, exportação e importação de backup JSON.
- Estrutura preparada para empacotamento Android com Capacitor.

## Abrir
Abra `index.html` num navegador moderno. Para instalar como PWA, publique os arquivos em um endereço HTTPS e use “Adicionar à tela inicial”. O service worker requer HTTPS ou localhost.

## Preparar APK (não incluído)
Com Node.js e Android Studio instalados:
1. `npm install`
2. `npx cap add android`
3. `npx cap sync android`
4. `npx cap open android`
5. No Android Studio, gere um APK de debug para instalar e testar.

Este pacote contém o projeto-fonte web e a configuração de empacotamento. Ele **não contém APK compilado**. O APK precisa ser compilado e testado no dispositivo.

## Limitações honestas
- O app não detecta automaticamente partidas nem mede mira, precisão ou desempenho dentro do Free Fire.
- O cronômetro depende de o app permanecer aberto; se interromper a sessão, use registro manual.
- Sons são efeitos curtos gerados no próprio aparelho; não há trilha musical externa.
- Os gráficos usam os registros inseridos pelo usuário.
- Os dados ficam no armazenamento local do navegador/aplicativo. Exporte backups regularmente.
