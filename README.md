# SPIKE Control — 0.1 experimental
Controle web independente para SPIKE Prime com firmware original SPIKE 3. Não instala firmware, não grava programas em slots. Usa comandos Python via PyREPL JS, biblioteca externa carregada por CDN, conforme exemplo WebSPIKE de Ethan Danahy. Internet necessária para carregar página e biblioteca; Bluetooth local para comandos.

## Publicação
Crie repositório público `spike-control` no GitHub, envie index.html e README.md na raiz. Settings > Pages > Deploy from a branch > main > / (root) > Save. Abra o endereço HTTPS exibido pelo GitHub em Chrome Android ou Chrome/Edge Windows. iOS não oferece Web Bluetooth nativo. Políticas institucionais podem bloquear Bluetooth/CDN.

## Teste obrigatório (adulto)
Feche Arcion e SPIKE oficial; ligue hub; use interface de conexão da biblioteca no topo. Configure três portas distintas e inversões, depois habilite. A/B/C são exemplos; direita invertida por padrão. Comece com velocidade baixa e rodas suspensas; teste garfo sem carga, sem atingir batentes. Use joystick virtual ou teclado WASD/setas, Q/E. Para gamepad conecte ao sistema primeiro, marque a opção e habilite novamente; analógico esquerdo e botões padrão 3/0. Escape ou botão vermelho desabilitam. Para voltar ao SPIKE oficial, desabilite, desconecte pela interface, feche página e reinicie hub se necessário.

## Limitações e segurança
Protótipo não validado em hub real. Cada comando de movimento tem duração nominal de 350 ms, renovado a cada 180 ms enquanto acionado. Isso pretende limitar movimento após perda de comunicação, mas filas de mensagens, firmware e biblioteca podem afetar a parada. Teste soltar controles, troca de aba, desconexão do gamepad, perda de Bluetooth e desligamento do hub antes de qualquer dinâmica. Se houver atraso ou movimento residual, não use com crianças. Não há sensores de limite do garfo; supervisão indispensável. O botão na página não é dispositivo de segurança certificado. Não execute se houver solicitações de atualização de firmware.

## Referências
- https://github.com/edanahy/WebSPIKE
- https://github.com/gabrielsessions/pyrepl-js (dependência externa, não redistribuída neste pacote)
- https://tuftsceeo.github.io/SPIKEPythonDocs/SPIKE3.html
