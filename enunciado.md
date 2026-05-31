Objetivo do trabalho
O objetivo deste trabalho é modelar o problema computacional descrito a seguir utilizando
estruturas de dados e algoritmos, em particular aqueles vistos na disciplina, que permitam
resolvê-lo de forma eficiente.
Serão fornecidos alguns casos de teste bem como a resposta esperada dos casos fornecidos
para que o aluno possa testar a corretude de seu algoritmo. Não obstante, recomenda-se
que o aluno crie casos de teste adicionais a fim de validar sua própria implementação. A
sua solução deve ser desenvolvida de duas formas independentes: uma utilizando uma abordagem gulosa, e outra utilizando divisão e conquista. Ambas
as implementações devem ser submetidas e documentadas.
O código-fonte da solução e uma documentação sucinta (relatório contendo no máximo
5 páginas) deverão ser submetidos via Moodle até a data limite indicada acima. A especificação do conteúdo do relatório e linguagens de programação aceitas serão detalhadas
nas seções subsequentes.
O enunciado a seguir inclui uma narrativa fictícia em tom de brincadeira, utilizada apenas
para fins ilustrativos e pedagógicos. Não representa situações reais nem deve ser interpretado como tal.
2 Definição do problema
Linos Torvaldo é um aluno do DCC com um projeto de vida ambicioso: construir, no
subsolo do seu laboratório, uma fábrica de pen drives customizados com a logomarca de
um pinguim usando óculos escuros.
A fábrica conta com n máquinas, cada uma capaz de produzir um pen drive por vez. A máquina i leva exatamente ki segundos para fabricar uma unidade — e assim que termina,
começa imediatamente a próxima. Todas as máquinas podem trabalhar simultaneamente e de forma completamente independente: enquanto a máquina 1 está gravando o
circuito, a máquina 2 já está prensando o invólucro, e assim por diante.
Linos recebeu um pedido urgente: um cliente quer t pen drives o mais rápido possível.
Ele quer saber qual é o menor tempo necessário para produzir exatamente t unidades,
distribuindo o trabalho entre as n máquinas da forma mais eficiente possível. Ele pode
1
TP2 – A Fábrica de Torvaldo Algoritmos I
decidir livremente quantas unidades cada máquina produz — o único requisito é que a
soma total seja exatamente t.
O problema parece simples à primeira vista. Linos até começou a implementar uma solução na madrugada, mas depois de algumas horas percebeu que o programa não terminava
a tempo para os casos maiores. Ele foi dormir sem resolver.
Na manhã seguinte, ele te encontrou no corredor e pediu ajuda. Como você acabou de
estudar algoritmos gulosos e divisão e conquista, você aceitou o desafio — e logo percebeu
que este problema tem uma solução óbvia, mas lenta, e uma solução elegante, mas nãoóbvia. Sua tarefa é implementar as duas.
Ambas as soluções devem produzir a mesma resposta. Sua documentação deve descrever,
justificar e comparar as duas abordagens — incluindo uma discussão sobre por que uma
delas não é adequada para os maiores casos de teste.
tempo (s)
0 1 2 3 4 5 6 7 8 9
Máq 1 (k=3) pen drive #1 pen drive #2
Máq 2 (k=2) #3 #4 #5 #6
Máq 3 (k=5) pen drive #7
T
∗ = 8 s
total: 2 + 4 + 1 = 7 pen drives em 8 s
Figura 1: Escalonamento ótimo para o Caso de Teste 1 (n = 3, t = 7, k = [3, 2, 5]).
A máquina 1 (k = 3) produz 2 unidades até t = 6 s; a máquina 2 (k = 2) produz 4
unidades até t = 8 s; a máquina 3 (k = 5) produz 1 unidade até t = 5 s. O tempo
mínimo para completar 7 pen drives é T∗ = 8 s, determinado pela máquina mais lenta
ainda trabalhando ao final. Qualquer distribuição alternativa resultaria em tempo igual
ou maior.
3 Exemplo do problema
3.1 Modelagem do problema
Este trabalho prático aborda dois paradigmas da ementa desta disciplina: algoritmos
gulosos e divisão e conquista. Para a resolução do problema, ambas as abordagens
devem ser descritas e implementadas, com análise de complexidade comparativa no relatório.
3.2 Formato da entrada esperada
O seu programa deverá processar um caso de teste em cada execução. A primeira linha
contém dois inteiros N e T: o número de máquinas (1 ≤ N ≤ 2 × 105
) e o número de
pen drives a produzir (1 ≤ T ≤ 109
). A segunda linha contém N inteiros k1, k2, . . . , kN
(1 ≤ ki ≤ 109
): o tempo em segundos que cada máquina leva para fabricar uma unidade.
2
TP2 – A Fábrica de Torvaldo Algoritmos I
3.3 Formato da saída esperada
Imprima um único inteiro: o menor tempo em segundos necessário para produzir exatamente T pen drives com as N máquinas trabalhando simultaneamente.
3.4 Casos de teste
Entrada 1:
3 7
3 2 5
Saída 1:
8
O escalonamento ótimo é ilustrado na Figura 1: a máquina 2 (a mais rápida, k = 2)
produz 4 unidades, a máquina 1 (k = 3) produz 2 e a máquina 3 (k = 5) produz 1,
totalizando 7 pen drives em exatamente 8 segundos.
Para verificar: em T = 8 segundos, a máquina 1 produz ⌊8/3⌋ = 2, a máquina 2 produz
⌊8/2⌋ = 4 e a máquina 3 produz ⌊8/5⌋ = 1. Total = 7 ≥ t. Em T = 7 segundos:
2 + 3 + 1 = 6 < 7. Portanto, T
∗ = 8.
Entrada 2:
1 1000000000
1000000000
Saída 2:
1000000000000000000
Uma única máquina muito lenta produz 109 unidades, cada uma levando 109
segundos:
o tempo total é 1018 segundos. Este caso é crítico para verificar que sua implementação
contém limites da divisão e conquista definidos corretamente. Soluções que sofram
overflow neste caso serão consideradas incorretas.
Entrada 3:
5 10
3 3 3 3 3
Saída 3:
6
Cinco máquinas idênticas de k = 3 produzem 2 unidades cada em 6 segundos, totalizando
10. Este caso verifica que sua solução distribui o trabalho de forma uniforme quando as
máquinas têm a mesma velocidade, e que o limite superior da divisão e conquista não
precisa ser T · max(k) — um limite mais apertado pode evitar overflow.
3
TP2 – A Fábrica de Torvaldo Algoritmos I
4 Implementação
O seu programa deverá ser implementado nas linguagens C, C++ ou Python, e deverá fazer uso apenas de funções da biblioteca padrão da linguagem. Não serão aceitos
trabalhos que utilizem qualquer outra linguagem de programação e/ou que façam uso de
bibliotecas que não a padrão.
O aluno pode implementar seu programa em qualquer ambiente (Windows, Linux, macOS,
etc.), no entanto, deve garantir que seu código compile e rode nas máquinas do DCC
(login.dcc.ufmg.br), pois será neste ambiente que o TP será corrigido. Note que essas
máquinas são acessíveis a todos os alunos do DCC com seu login e senha, podendo inclusive
ser realizado acesso remoto via SSH. O aluno pode buscar informações no site do CRC
do DCC (https://www.crc.dcc.ufmg.br/).
O programa deve alternar entre as duas implementações via argumento de linha de comando: –guloso para a abordagem gulosa e –dc para a abordagem de divisão e conquista.
Ambas devem produzir a mesma saída para qualquer entrada válida.
$ ./tp02 --guloso < casoTeste01.txt
$ ./tp02 --dc < casoTeste01.txt

5.2 Implementação
O código-fonte submetido deve conter todos os arquivos-fonte e o Makefile (para soluções
em C e C++) usado para compilar o projeto. Lembre que seu código deve ser legível:
utilize nomes de variáveis descritivos e comente as partes relevantes.

