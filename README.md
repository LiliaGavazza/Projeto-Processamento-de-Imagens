
# Além da porosidade: sensibilidade da conectividade tridimensional dos poros à filtragem e segmentação de imagens de microtomografia de raios X

Este repositório reúne os códigos e as análises desenvolvidos no projeto **"Além da Porosidade: Influência de Métodos de Segmentação na Caracterização da Conectividade de Rochas Digitais"**, dedicado à investigação de como diferentes estratégias de filtragem e segmentação influenciam a caracterização morfológica e topológica de meios porosos em imagens tridimensionais de microtomografia de raios X (µCT).

O estudo compara métodos tradicionais de processamento de imagens e uma rede neural convolucional (CNN), utilizando tanto uma rocha sintética com máscara de referência conhecida quanto uma amostra experimental de Indiana Limestone.

### Objetivos

O objetivo principal é investigar se diferentes métodos de segmentação, mesmo quando produzem estimativas semelhantes de porosidade, preservam igualmente a estrutura e a conectividade da rede porosa.

São avaliados:

- Os efeitos de diferentes filtros sobre a segmentação de imagens tridimensionais;
- A influência dos métodos de limiarização na estimativa de porosidade;
- A sensibilidade das métricas de conectividade a variações do limiar e da região de interesse (ROI);
- A capacidade dos métodos de segmentação em identificar gargantas e conexões entre poros;
- A transferência de uma CNN treinada com dados sintéticos para uma amostra experimental.

### Amostras analisadas

#### 1. Rocha sintética

Foi desenvolvido um volume tridimensional sintético contendo cavidades elipsoidais, microporos e um canal sinuoso que conecta diferentes regiões porosas. O volume apresenta porosidade de referência de **21,03%** e possui uma máscara verdadeira, permitindo avaliar quantitativamente a qualidade das segmentações.

O modelo também incorpora desfoque, ruído Gaussiano e variações de intensidade para simular características de imagens experimentais de µCT.

#### 2. Indiana Limestone

A amostra experimental corresponde a uma rocha Indiana Limestone imageada por microtomografia de raios X na linha de luz **MOGNO**, do Centro Nacional de Pesquisa em Energia e Materiais (CNPEM).

As análises foram realizadas em uma região de interesse (ROI) de **80 × 112 × 112 voxels**, extraída do volume original. Como não existe uma máscara de referência para essa amostra, os resultados são interpretados em termos de dispersão entre métodos, concordância e sensibilidade às condições de segmentação, e não como medidas diretas de acurácia.

### Métodos

#### Filtragem

Foram avaliadas quatro condições de pré-processamento:

| Método | Parâmetros |
|---|---|
| Sem filtro | Controle |
| Gaussiano | σ = 1 voxel |
| Mediana | Janela 3 × 3 × 3 |
| Non-Local Means (NLM) | h = 0,085; bloco = 3; busca = 3 |

#### Segmentação

Após a filtragem, foram aplicados dois métodos de limiarização global:

- Otsu: determina o limiar a partir da distribuição de intensidades da imagem.
- Li: utiliza o critério de entropia cruzada mínima para determinar o limiar.

Os limiares são recalculados individualmente para cada imagem processada.

#### Análise de conectividade

A caracterização da rede porosa não se limita à estimativa da fração volumétrica de poros. São utilizadas as seguintes métricas:

- Porosidade (ϕ): fração de voxels classificados como poros.
- Dice e IoU: métricas de sobreposição entre máscaras, utilizadas na avaliação contra a referência sintética.
- Maior componente conexa (Cmax): fração do volume poroso pertencente à maior componente conexa.
- Percolação: verifica se uma mesma componente conexa conecta duas faces opostas do volume em determinada direção.
- Regiões de junção do esqueleto: estimativa de ramificações da estrutura porosa a partir do esqueleto tridimensional.

A conectividade é calculada com vizinhança de 26 voxels, enquanto o esqueleto é obtido pelo método de afinamento 3D de Lee.

#### Rede neural convolucional (CNN)

Também foi desenvolvida uma CNN 2D para segmentação de imagens sintéticas. A arquitetura utiliza três camadas convolucionais, com 12, 16 e 16 filtros, seguidas de uma camada de saída 1 × 1.

O treinamento utiliza volumes sintéticos com diferentes configurações de ruído, desfoque e geometria. Após a avaliação em volumes sintéticos independentes, a rede é aplicada à ROI experimental de Indiana Limestone, sem retreinamento, para investigar as limitações da transferência entre domínios.

### Análises de robustez

Além da comparação direta entre os métodos, foram realizadas análises de sensibilidade envolvendo:

- Deslocamento do limiar de Otsu entre −0,35 e +0,35 desvios-padrão da intensidade;
- Controle da porosidade entre diferentes condições de filtragem;
- Divisão dos volumes em quatro regiões de interesse menores;
- Avaliação de quatro realizações sintéticas independentes;
- Variação dos parâmetros dos filtros Gaussiano, mediana e NLM.

Essas análises permitem investigar a influência das escolhas de processamento sobre a porosidade estimada e a conectividade observada.

### Tecnologias e dependências

O projeto foi desenvolvido em Python, utilizando as seguintes bibliotecas:

| Biblioteca | Versão utilizada |
|---|---|
| Python | 3.12.7 |
| NumPy | 2.5.1 |
| SciPy | 1.16.1 |
| scikit-image | 0.26.0 |
| PyTorch | 2.15.0 |
| pandas | 2.3.1 |

Outras bibliotecas utilizadas no processamento e na visualização incluem Matplotlib.


**Reprodutibilidade:** o protocolo utiliza semente global 2026. Os parâmetros e as versões das bibliotecas são registrados em `configuracao.json`, permitindo documentar as condições utilizadas na geração dos resultados.


### Autoria

**[B. Guedes Pereira](https://github.com/Bruna-guedes09)**

Ilum – Escola de Ciência  
Centro Nacional de Pesquisa em Energia e Materiais (CNPEM)

**[L. H. Gavazza Pessôa](https://github.com/LiliaGavazza)**  

Ilum – Escola de Ciência  
Centro Nacional de Pesquisa em Energia e Materiais (CNPEM)

### Orientação

**[J. Almeida](https://github.com/jamesmalmeida)**

### Referências


BUADES, Antoni; COLL, Bartomeu; MOREL, Jean-Michel. A non-local algorithm for image denoising. In: IEEE COMPUTER SOCIETY CONFERENCE ON COMPUTER VISION AND PATTERN RECOGNITION (CVPR), 2005, San Diego. Proceedings [...]. v. 2, p. 60–65, 2005. DOI: https://doi.org/10.1109/CVPR.2005.38.

HARRIS, Charles R. et al. Array programming with NumPy. Nature, v. 585, p. 357–362, 2020. DOI: https://doi.org/10.1038/s41586-020-2649-2.

LEE, Ta-Chih; KASHYAP, Rangasami L.; CHU, Chong-Nam. Building skeleton models via 3-D medial surface/axis thinning algorithms. CVGIP: Graphical Models and Image Processing, v. 56, n. 6, p. 462–478, 1994.

LI, C. H.; LEE, C. K. Minimum cross entropy thresholding. Pattern Recognition, v. 26, n. 4, p. 617–625, 1993. DOI: https://doi.org/10.1016/0031-3203(93)90115-D.

MCKINNEY, Wes. Data structures for statistical computing in Python. In: PYTHON IN SCIENCE CONFERENCE, 9., 2010. Proceedings [...]. p. 56–61, 2010.

OTSU, Nobuyuki. A threshold selection method from gray-level histograms. IEEE Transactions on Systems, Man, and Cybernetics, v. 9, n. 1, p. 62–66, 1979. DOI: https://doi.org/10.1109/TSMC.1979.4310076.

PASZKE, Adam et al. PyTorch: an imperative style, high-performance deep learning library. In: ADVANCES IN NEURAL INFORMATION PROCESSING SYSTEMS, 32., 2019. Proceedings [...]. p. 8024–8035, 2019.

RONNEBERGER, Olaf; FISCHER, Philipp; BROX, Thomas. U-Net: convolutional networks for biomedical image segmentation. In: INTERNATIONAL CONFERENCE ON MEDICAL IMAGE COMPUTING AND COMPUTER-ASSISTED INTERVENTION (MICCAI), 2015. Medical Image Computing and Computer-Assisted Intervention – MICCAI 2015. Lecture Notes in Computer Science, v. 9351. Cham: Springer, 2015. p. 234–241. DOI: https://doi.org/10.1007/978-3-319-24574-4_28.

VAN DER WALT, Stéfan et al. scikit-image: image processing in Python. PeerJ, v. 2, e453, 2014. DOI: https://doi.org/10.7717/peerj.453.

VIRTANEN, Pauli et al. SciPy 1.0: fundamental algorithms for scientific computing in Python. Nature Methods, v. 17, p. 261–272, 2020. DOI: https://doi.org/10.1038/s41592-019-0686-2.

SCIKIT-IMAGE. scikit-image: image processing in Python. Documentação oficial. Disponível em: https://scikit-image.org/docs/stable/. Acesso em: 30 nov. 2026.

SCIPY. SciPy: scientific computing tools for Python. Documentação oficial. Disponível em: https://docs.scipy.org/doc/scipy/reference/ndimage.html. Acesso em: 30 nov. 2026.




