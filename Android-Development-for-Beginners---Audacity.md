# Palavras do Vocabulário
Durante o curso você será exposto a um novo vocabulário do Android. Então para deixá-lo confortável nós construímos este Glossário de Vocabulários Android, que você pode buscar referências toda vez que precisar procurar pela definição de uma palavra. Quanto mais utilizá-lo, você vai reforçar seu aprendizado e memorizar alguns termos!

Palavras do Vocabulário screenshot

E caso você esteja se perguntando quais as novas palavras que forem introduzidas em um vídeo, certifique-se de verificar as Notas do Instrutor, que estão logo abaixo de cada vídeo. Palavras do Vocabulário nas Notas do Instrutor
4/17
![](https://lh3.googleusercontent.com/Z6DdiqWszcnjpUSscX6r4FjjhJYNwBV4lZjDmHrYqC_YOum1s7sl-moxWZ1RfIfdW-6GjgLsi4VaozhCvl0F=s0#w=795&h=448)

***

# **Views**
Quiz: Views
Camel case é uma convenção que não se limita a programação. Se você já utilizou FedEx, ouviu música usando um iPod, criou um PowerPoint, ou comeu no McDonalds, você encontrou camel case! Utilizamos muitas novas palavras nesse vídeo!

* Layout - The layout of an app is the design or arrangement of what the user sees on the screen. This user interface is composed of rectangular areas called Views. Big Views can contain smaller Views, and there is always a biggest View that contains all the others.

* User Interface - The user interface of an app is what we see on the screen of the Android device. It consists of one or more rectangular areas called Views, which display information. Some of the Views—the buttons, for example—also respond to a touch.

* TextView - A View is a rectangular area on the screen. One type of View is a TextView, which displays one or more lines of text. A TextView on the screen is drawn by a Java object inside the Android device. In fact, the Java object is the real TextView. But when talking about what the user sees, it’s convenient to refer to the rectangular area on the screen as the “TextView”.

* ImageView - A View is a rectangular area on the screen. One type of View is an ImageView, which displays an image such as an icon or a photograph. An ImageView on the screen is drawn by a Java object inside the Android device. In fact, the Java object is the real ImageView. But when talking about what the user sees, it’s convenient to refer to the rectangular area on the screen as the “ImageView”.
Button

* Camel case -  computer is a machine that follows a list of instructions called a program. An Android device is a computer and an app is a program. We often name the things inside the device with a two-word phrase such as “linear layout” or “main activity”. But our language Java does not permit a space between the two words of a name. When eliminating the space, we capitalize the second word so we can see where one word ends and the next one begins. This typographic convention is called camel case, and it yields many of the words that give Android programming its distinctive flavor: LinearLayout, MainActivity, onClick.


Não se preocupe se você não memorizar elas. Você pode ver suas definições clicando [aqui](https://developers.google.com/android/for-all/vocab-words/?utm_source=udacity&utm_medium=course&utm_campaign=android_basics) e buscando por elas. Acredite ou não, desenvolvedores profissionais não memorizam tudo -- procurar por informação é uma parte principal do trabalho! Você pode ver as definições no [no Glossário de Vocabulário Android](https://developers.google.com/android/for-all/vocab-words/?utm_source=udacity&utm_medium=course&utm_campaign=android_basics)

****Quiz

![](https://lh3.googleusercontent.com/-MAo5vCE9dLBI6jSg9XhnFdlDBZSj30C2JGKG-buDADJPM7OA4elhlcgTLONZD8QxsuNwMDcpBUymG80Aw=s0#w=1408&h=792)

****Answer
A- ImageView
B-TextView
C-TextView
D- TextView
E - Button

***

#Falando com seu Telefone

No Android nós usamos o XML para definir nossas Views. 

***
#Sintaxe XML


`<TextView` <br/>
`android:text="Happy Birthday"` <br/>
`android:textColor="@android:color/white"` <br/>
`android:background="@android:color/black"`<br/>
`android:layout_width="200dp"` <br/>
`android:layout_height="300dp" />` <br/>


1. Qual o nome do Elemento XML acima? <br/>
R. TextView

2. Liste todos os atributos sem os valores dos atributos separados por vírgula. <br/>
R. android:text, android:textColor, android:background, android:layout_widht, android:layout_height

3. Em que número da linha está a tag closed?<br/>
R. Na sexta linha



Quiz: Sintaxe XML
Aqui estão as palavras que introduzimos nesse vídeo:

* elemento XML
* Tag
* Tags de fechamento (Self-closing tags)
* Atributos
* Sintaxe
Você pode procurar por suas definições no Glossário de Vocabulários Android. Acredite ou não, desenvolvedores profissionais não memorizam tudo -- procurar por informação é uma parte principal do trabalho! Correção: Nós listamos incorretamente um dos atributos como sendo android:layout_weight. O atributo correto é android:layout_width.

***

#Altere a TextView

Quiz: Altere a TextView
Words we used in this video:

1. Android Studio
2. Dispositivo
3. Pixels independentes de densidade (ou Density Independent Pixels)
Você pode procurar por suas definições no Glossário de Vocabulários Android.

[Link para o Visualizador XML](http://labs.udacity.com/android-visualizer/?_ga=1.267864398.174645959.1473997611#/android/text-view)

Caso você esteja se perguntando, 48dp equivale aproximadamente a 9mm de tamanho físico. Veja mais informações [aqui](http://www.google.com/design/spec/layout/metrics-keylines.html#metrics-keylines-touch-target-size)

**O que Pixels Independente de Densidade realmente significam?** Você pode estar familiarizado com um pixel, que é uma pequena área iluminada na tela. Telas são basicamente feitas com centenas de mulhares destes pixels. Por este motivo nos usamos dp, para definir o tamanho dos objetos na tela.

**Então o que é um pixel "independente de densidade"?** Bem, telas melhores, muitas vezes, têm mais pixels na mesma quantidade de espaço. O número de pixels em um espaço fixo é conhecido como a densidade de pixel da tela.

***

#Obtendo erros passados

Quiz: Obtendo erros passados
Observe que o Android utiliza a ortografia do Inglês Americano da palavra "cinza" (ou "gray").

Passos para Debug:

1. Leia a mensagem de erro
2. Compare com um código funcionando
3. Desfaça
4. Peça ajuda
Link para o [Visualizador](http://labs.udacity.com/android-visualizer/?_ga=1.133458126.174645959.1473997611#/android/xml-syntax-errors)XML

Link para as [Dicas de Views comuns](https://drive.google.com/file/d/0B5XIkMkayHgRMVljUVIyZzNmQUU/view)

Link para [código de exemplo](https://gist.github.com/anonymous/8bb1c5d7e4d3e434fb10)

Você pode fazer uma pequeno treinamento sobre Material Design no site do Android [aqui](https://developer.android.com/training/material/index.html). Na verdade neste site contém um treinamento completo sobre android.

