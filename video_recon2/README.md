# Body Trace 02

Rastreamento de uma pessoa pela webcam com MediaPipe Pose Landmarker e Canvas 2D.

## Executar no Windows com XAMPP

1. Baixe o ZIP do repositório e extraia a pasta `video_recon2`.
2. Copie essa pasta para `C:\xampp\htdocs\video_recon2`.
3. Inicie o Apache no painel do XAMPP.
4. Abra [http://localhost/video_recon2/](http://localhost/video_recon2/) no Chrome ou Edge.
5. Clique em **Ativar câmera** e permita o acesso.

Também é possível servir a pasta com `python -m http.server 8000` e abrir `http://localhost:8000/`. Em outro computador da rede, use HTTPS para permitir o acesso à câmera. Um endereço HTTP da rede local pode ser bloqueado pelo navegador.

## Visualizações

- **Pontos corporais** mostra até 33 pontos estimados, incluindo rosto, ombros, braços, quadris, pernas e pés.
- **Esqueleto** desenha ossos, articulações, costelas e crânio sobre a imagem. O desenho acompanha os pontos estimados.
- **Pontos + esqueleto** combina as duas camadas.
- Desmarque **Mostrar vídeo** para ver a representação sobre a grade. A câmera continua ativa enquanto o rastreamento estiver ligado.
- **Espelhar câmera** alterna a orientação da imagem e das sobreposições.
- **Nomes dos pontos** identifica os pontos no modo de pontos ou combinado.

## Presença e alertas

O alerta aparece quando nenhuma pose é detectada durante o tempo configurado, inicialmente 5 segundos. O som é opcional. A presença retorna automaticamente quando uma pose é encontrada. Falhas de câmera e rastreamento são exibidas separadamente.

O modelo acompanha uma pessoa por vez. Para obter o corpo inteiro, enquadre cabeça e pés, evite oclusões e mantenha iluminação uniforme. O modo leve prioriza velocidade. O completo pode oferecer melhor precisão e exigir mais processamento. Os pontos e o esqueleto são estimativas e podem variar quando partes do corpo ficam ocultas.

## Dependências e privacidade

O `index.html` contém a interface e o código da aplicação. O navegador baixa o MediaPipe Tasks Vision 0.10.21, WebAssembly e o modelo selecionado pela internet. Não são necessários PHP, banco de dados ou instalação de pacotes. A inferência é feita no navegador e o aplicativo não grava nem envia imagens da câmera.

Mantenha a aba aberta e visível para acompanhar o alerta. Navegadores podem suspender abas em segundo plano. O alerta depende da detecção da pose e pode falhar com baixa iluminação, oclusão ou pessoa muito distante.
