Como o módulo **FaceRecognition** é o módulo principal deste trabalho, e consequentemente possui diversas classes, optou-se por gerar uma documentação separada para este módulo, a qual pode ser acessada por meio do seguinte link: [https://kelvins.github.io/Reconhecimento-Facial/build/html/index.html](https://kelvins.github.io/Reconhecimento-Facial/build/html/index.html)

Resumidamente o módulo FaceRecognition possui a seguinte estrutura:

Pasta **algorithms**:

* **eigenfaces**: disponibiliza o algoritmo de reconhecimento facial eigenfaces por meio da biblioteca OpenCV.

* **fisherfaces**: disponibiliza o algoritmo de reconhecimento facial fisherfaces por meio da biblioteca OpenCV.

* **lbph**: disponibiliza o algoritmo de reconhecimento facial lbph por meio da biblioteca OpenCV.

* **sift**: disponibiliza o algoritmo de reconhecimento facial sift por meio da biblioteca OpenCV.

* **surf**: disponibiliza o algoritmo de reconhecimento facial surf por meio da biblioteca OpenCV.

Pasta **classes**:

* **auxiliary**: disponibiliza funções auxiliares que podem ser utilizadas por todas as outras classes, tais como: carregar todas as imagens de uma pasta, calcular a precisão, salvar um arquivo de texto, concatenar imagens, entre outras.

* **ensemble**: classe que disponibiliza a opção de utilizar diversos métodos de reconhecimento facial e utilizar um método de votação para combinar os resultados, gerando assim um comitê de máquinas.

* **face_recognition**: uma das classes principais, a qual é responsável por obter o método de reconhecimento facial selecionado e executá-lo em todas as imagens da base de teste armazenando os resultados.

* **report**: classe utilizada para gerar relatórios e saídas de resultados. É possível _printar_ os resultados na tela, salvar os resultados em um arquivo de texto e até mesmo salvar todas as imagens concatenadas (imagem de teste - predição) em diversos arquivos de imagem.

* **voting**: classe que disponibiliza dois métodos de votação, majoritário e ponderado, os quais são utilizados pela classe ensemble para definir o resultado do comitê de máquinas.