# Controle SPIKE — V4

Controle universal para LEGO SPIKE Prime, firmware original SPIKE 3. Baseado no transporte BLE que funcionou na V3; a extensão para até seis motores ainda necessita de validação física.

## Publicação
Extraia o ZIP e envie index.html, sw.js, manifest.webmanifest, icon-192.png e icon-512.png para a raiz do repositório GitHub Pages. Substitua o index.html antigo. Mantenha controle-v3.html como alternativa. HTTPS é necessário para Web Bluetooth e service worker.

## Uso
1. Abra no Chrome Android ou Chrome/Edge no PC. Feche outros aplicativos conectados ao hub.
2. Conecte por Bluetooth. Abra ⚙ e escolha um slot comprovadamente livre. Preparar controle grava um programa comum no slot e inicia o programa; não troca firmware. Pode substituir o programa existente no slot.
3. Adicione/remova/reordene controles. Cada porta deve aparecer uma única vez. Configure sentido e velocidade. Conclua e habilite.
4. Teste com rodas suspensas. Solte o controle, pressione PARAR e teste perda de Bluetooth. O programa tenta parar após 350 ms sem comandos; não é uma função de segurança certificada. Desligue fisicamente o hub se necessário.
5. Para voltar ao LEGO SPIKE, pare, desconecte pelo menu, feche o app e reinicie o hub se necessário.

## Offline
Abra online, aguarde Offline pronto e instale pelo Chrome (Instalar aplicativo / Adicionar à tela inicial). Feche o app, desligue Wi-Fi e dados móveis, mantenha Bluetooth ligado e reabra o app instalado. Teste conexão e movimento antes da atividade. Os arquivos ficam no cache local, que pode ser removido pelo sistema ou pelo usuário. Não depende de CDN. Atualizações precisam de internet; feche todas as janelas antigas e reabra.

## Controle físico
Ative a opção no menu; configure índices dos eixos e botões por controle. O modo físico desativa toque. Use controles momentâneos e mantenha velocidades baixas.
