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

#Android Development For Beginners
Thank you for signing up for the course! We look forward to working with you and hearing your feedback in our forums.

Need help getting started? 

Find an answer to your question in the Udacity FAQ
Learn about different parts of the Classroom in Udacity [Introduction](https://www.udacity.com/wiki/udacityintroduction)
**Contents**

1 [Course Resources](https://www.udacity.com/wiki/ud837#course-resources)<br/>
1.1 [Additional Documentation](https://www.udacity.com/wiki/ud837#additional-documentation)<br/>
1.2 [Downloadable Materials](https://www.udacity.com/wiki/ud837#downloadable-materials)<br/>
2 [Course Syllabus](https://www.udacity.com/wiki/ud837#course-syllabus)<br/>
2.1 Lesson 1: [Building Layouts](https://www.udacity.com/wiki/ud837#lesson-1-building-layouts)<br/>
2.2 Lesson 2: [Making an App Interactive](https://www.udacity.com/wiki/ud837#lesson-2-making-an-app-interactive)<br/>
2.3 Lesson 3: Work with the Android Framework and [Control Flow](https://www.udacity.com/wiki/ud837#lesson-3-work-with-the-android-framework-and-control-flow)<br/>
3 Acknowledgements
Course Resources

**Additional Documentation**

[The Android XML Visualizer](http://labs.udacity.com/android-visualizer/#/android/sandbox)<br/>
[Common Android Views Cheat-sheet](http://labs.udacity.com/images/Common-Android-Views-Cheat-Sheet.pdf)<br/>
[Java Data Types Cheat-Sheet](http://labs.udacity.com/images/Java-Data-Types-Cheat-Sheet.pdf)<br/>
[Layout Cheat-Sheet](http://labs.udacity.com/images/Layout-Cheat-Sheet.pdf)<br/>
[Vocabulary Words](https://developers.google.com/android/for-all/vocab-words/)
[Android Developers Website](http://developer.android.com/index.html)<br/>
[The Material Design Specification](http://www.google.com/design/spec/material-design/introduction.html)<br/>

**Downloadable Materials**

You can download Supplemental Materials, Lesson Videos and Transcripts from Downloadables (bottom right corner of the Classroom) or from the Dashboard (first option on the navigation bar on the left hand side).

The final code for the course is freely available in three Github repositories. Github is a website that facilitates sharing code online. Code on Github is organized via the Git version control system. To learn more about Git and Github, consider taking our version control course.

Code for [Happy Birthday](https://github.com/udacity/Happy-Birthday)<br/>
Code for [Just Java](https://github.com/udacity/Just-Java)<br/>
Code for [Court Counter](https://github.com/udacity/Court-Counter)<br/>
Course Syllabus<br/>

Lesson 1: Building Layouts

In this lesson you'll learn about various Views and ViewGroups used to make layouts for your Android apps. Topics include:

Writing XML
TextViews and ImageViews
Styling your views
Positioning your views with ViewGroups
LinearLayout weight
Using RelativeLayout to position views relative to each other
Following Lesson 1 is Practice Set 1, where you will:

Download Android Studio
Make a Hello World Application and run it on your phone
Create a Birthday Card Application
Create your own custom card and video for the Make Your Own Card showcase!
Happy Birthday App

Lesson 2: Making an App Interactive

In this lesson you'll start learning Java by creating the JustJava coffee ordering app seen below:

Just Java App

Topics include:

Making a button click execute code
Having the app evaluate math expressions
Declaring, initializing and using variables
Variable scope
Nested layouts
The String datatype
Combining Strings, ints and variables with concatenation
Following Lesson 2 is Practice Set 2, where you will:

Identify incorrect variable declarations and initializations
Determine program output
Determine whether variables should be local or global
Build the CourtCounter basketball scoring app seen below:
Court Counter App

Lesson 3: Work with the Android Framework and Control Flow

In this lesson you'll finish the JustJava coffee ordering app by adding more coffee ordering options and nuanced control flow. You'll learn about object oriented programming so that you can harness several features of the Android Framework. Topics include:

Method declaration and calling
Parameters and return values
An introduction to Object Oriented Programming
Changing the attributes of your views dynamically
Creating conditional logic using if/else statements
Following Lesson 3 is the course's final project 5 Things. For the final project you will create an educational app that teaches the user five things. During this project you will:

Plan out your app design prior to coding, based on user feedback and needs
Take an app layout from drawing to XML code
Create, position, and style views
Create interactivity through button clicks and Java code
Students enrolled in the class for pay can submit the final project for review. To learn more about the final project, click here.

Acknowledgements

Instructor: Katherine Kuan
Course Developers: Kunal Chawla, Lyla Fujiwara
Production Lead: Kagure Kabue
Director: Anthony Veneziale
Video Editors: Larry Madrigal, Ira Torrey, Kim Dryden, Geoff Norman
Project Managers: Jennie Kim Eldon, Jay Harman
QA and Student Support: Ophir Silverman, Brynn Claypoole, Jessica Lin, Jeremy Silver
Vocab Word Glossary: Mark Meretzky, Omoju Miller, Neto Marin
Case studies and Googlers' Montage: Liza Patnoe, Liz Cabrera, Gabe Pannell, Nilesh Bell-Gorsia, Isidoro Cosentino, Arthur Lee, Ray Tarara, Kyung Lee, Cara Barry, Michael Berwick, Anna Lena Isaksson
Interviewees: Kirill Grouchnikov, Alice Yang, Gene Gurkoff, Richard Price, Andrew Bastawrous, Jason Titus, Shailen Tuli, Angela Navarro, Elena Kon
Course Advisors: Natalie Villalobos, Peter Lubbers, Stuart Frye, Reto Meier, Jocelyn Becker, Laura Weitzel, Amy Sitaram, Sarah Clark
Beta Testers: Alex Kang, Shanea King-Roberson, Dylin Martin, Sarah Tsui, Elizabeth Padilla, Katherine Miller, Melissa Powel, Melissa Daniels

And a special thanks to Ben Jaffe, for building the truly awesome [Android XML Visualizer](http://labs.udacity.com/android-visualizer/#/android/sandbox) just for this course!