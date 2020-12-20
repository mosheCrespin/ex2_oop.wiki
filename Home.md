![pokemon Image](https://rewards.nianticlabs.com/pokemongo/assets/images/heroes/pokemongo.jpg)

# General Introduction
this project Divides to two sections
## introduction to section 1 - **The Graph**
this part represents a directional weighted graph and there are some algorithms in this part , You can find all the interfaces and the implementation classes in this Path `src->api`
by the way put attention that Our graph can provid support for up to 10^6 nodes and 10^7 edges.
for more specific information of how exactly everything works go to Readme.md
## introduction to section 2 - **The Game**
This section is responsible for managing the Pokemon Game, this section knows how to communicate with the server of the game and of course how to connvert the information who came from te server into objects that we can 'work' with them.
in this section there are 8 clases:
`CL_Agent` this class responible to a single agent (object) including his ID and some other agent information.
`CL_pokemon` this class responible to a single pokemon (object) including all the information we need to the game.
`MyLoginPage` this class responsible to the entrence screen, in that screen there are 2 `JTextField` that responsible to get the ID and the Level number from the user. Of course this page passes the data entered to the relevant class (Ex2.java).
`MyJframe` and `MyPanel` these clases responsible to show the game to the user using class.
`AgentsManaging` this class is responsile to manage each agent using threads. in this class there is an algorithm who knows how to give each agent Pokemon to eat.
`Ex2` this is my main class, this class is responsible to the connectiions between all the other classes. and of course ןnitialize all the information who came from the server.
there is a package in this path `src->gameClient->uti` this package contains 4 other classes:
`Point3D` this class responsible for vector in the Third dimension (x,y,z).
`Range` this class holding the range between to points(double) in the area.
`Range2D` this class holding the range between two points from the shape of (x,y), this class using the class `Range`.
`Range2Range` this class responsible to the conversion between the frame of the GUI to (and from) the world of the game.

# So, how does this Pokemon game work?
in this game there are 24 levels (0-23), each lavael has a map (a graph), pokemons and agents. the main idea of the game is that every agent will eat as many Pokemon as possible. this game Based on communication with the server of the game, the sever sends us the graph and the pokemons, so in our side we need to manage the agents so we will get the best score in the game using our algorithm.
at the begining of the game the server sends us the map (a graph) and the pokemons in a Json format, we need to proccess it and decide where to put the agents. after the first initialization the game starts and any agent has his own algorithm to do his best. ofcourse each level as it's own timer(30-60 sec). if you want to understand how exactly the algorithm works, go to `Readme.md`
## Personal grades
![](https://github.com/mosheCrespin/ex2/blob/master/Screenshot%202020-12-21%20003050.jpg)
## chosen screenshots:
![](https://github.com/mosheCrespin/ex2/blob/master/Screenshot%202020-12-21%20003253.jpg)
![](https://github.com/mosheCrespin/ex2/blob/master/Screenshot%202020-12-21%20003120.jpg)






