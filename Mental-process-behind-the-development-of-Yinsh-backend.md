One day while walking through the streets, I found a board game shop. Board games are one of my favorite hobbies, so I decided to enter just to peek a little. One of my surprises was finding in there Yinsh, a game I'd been hunting for long and highly praised as one of the best abstract games out there. So I bought it, played it... and damn I loved it!

I like to practice and hone my development skills in order to create a strong profile, and one of the biggest challenges I still have to face is developing a full-fledged application using a functional programming approach, so I decided to implement Yinsh logic with F#. From prior experiences, whenever you are faced with the development of a complex algorithm a functional-oriented language made it way easier to implement and less buggy for me in less time.

So... How I implemented Yinsh? This article intends to explain the mental process I performed from scratch to implement the Domain and the main algorithms that comprise the development and some thoughts for future improvements. This document and the whole project will serve me as a platform for to teach functional programming and development in general. Please, feel free to contribute to this project if you feel free. If someone feels like could add some frontend, please feel free to do so!

## Requirements and Domain modeling

I probably haven't followed a strict methodology in order to gather requirements and model the Domain. I just basically relied upon creativity, understanding and evolution of the domain based on the requirements of the game. In fact most of the requirements are based on the [rules](http://www.boardspace.net/yinsh/english/rules.htm).

Before proceeding to implement anything and given the requirements, you need to acknowledge the pieces that conform your Domain and how the different entities interact with each other. In this example I could differentiate several entities:

- A board
- 85 intersections, interconnected from 6 different directions. Each intersection occupies one position in the board, and can hold one piece.
- Pieces, with two types: Rings and tokens/markers
- Two players: White and Black (with white and black pieces)

With the main identities identified, I could start implementing my Domain model in a very basic way. Let's see which process I followed.

## The method to solve the problem of implementing Yinsh

### Domain modeling, representation and evolution

Before breaking down the process and design evolution I made to the code, I want to refer to a very interesting post I found explaining a method about [how to develop complex algorithms](https://simpleprogrammer.com/2011/01/08/solving-problems-breaking-it-down/). We could summarize the method to the following steps:

1. Read the problem completely twice.
2. Solve the problem manually with 3 sets of sample data.
3. Optimize the manual steps.
4. Write the manual steps as comments or pseudo-code.
5. Replace the comments or pseudo-code with real code.
6. Optimize the real code.

First off, the board. I had to understand and figure out how the intersections and the board relate to each other and how to represent this relationship (Read my problem). At first, given how cool hexagons are and the "hexagonish" shape of the Yinsh board I thought an hexagon-grid structure could help. So I read about [hexagon grid](http://www.redblobgames.com/grids/hexagons/implementation.html). However, if you take a look at a [Yinsh board](http://www.gipf.com/yinsh/notations/images/yinsh-schema-1.gif) you'll find it does not have a regular hexagonal shape, it has a quite weird shape. Even some coordinates like A1 do not exist in the board. There are 11 letters in one coordinate and 11 numbers in the other one, but only 85 intersections, far from 11*11 = 121. I thought then of trying to represent them in a matrix, but it will be hard enough.

At first and for the sake of getting it work, I stored the Intersections inside the class Board as a list. However, having a list posed a problem in performance when my algorithms (see below for the algorithms) needed to perform lookups by position in the board (Cost O(n) of a list vs amortized O(1) of dictionaries). So in the end, I optimized (remember the 6th step) it by representing a Board just as a map/dictionary of hard-coded positions as key, and each intersection stores a state (empty or filled with a piece). A dictionary has worked quite well, although that now that I'm writing maybe a graph structure (with nodes and edges) could work as well (and use libraries with implemented search algorithms). But that would be overkill, since we can simulate the edges of a graph by calculating the coordinate of the next intersection in a given direction and then looking up this dictionary.

To sum up, after reading the problem twice, this is what I have obtained so far:

- Two types of pieces, Rings and Tokens. Rings and token can be either Black or White
- 2 Players, and each player has its own record of how many rows he/she has completed
- Each intersection (with the exception of intersections in edges) has 6 possible directions to move to an adjacent intersection (Top, TopLeft, TopRight, Bottom, BottomLeft, BottomRight)
- Each intersection can be Empty or Filled with a Piece

To be honest, I needed a whole day (with a nap in between) to figure this out as I tried to understand the problem and the domain. It's not easy to figure everything at once (domain evolves and improves as you give it some time and your monkey brain tries to assimilate all of this).

Doing some retrospective, I did all of this inside out. Developing this stuff with a **TDD approach** would had made the discoverability and design much easier since Unit Tests and TDD help a lot in guiding the design of your application.

### Implementation of the most important algorithms

Then let's come up with understanding of the Business requirements according to the rules of Yinsh:

1. Players take turns to do actions
2. The game is split in two phases. In the first phase you can only place Rings in intersections until you run out of them. In the second phase, you place tokens and move the rings until the end.
3. You can only place tokens in positions with a ring, then you need to move the ring. Move is restricted to several positions according to rules.
4. When moving the Ring, every jumped token must be flipped (color swapped)
5. Once a move is completed, we need to check the board to check if any Five in a Row occurred.
6. If it occurred, we need to remove those tokens that conform a five in a row and score 1 row for the corresponding player (according to the color of the token player).
7. After scoring, we need to check win conditions (any player >= 3 rows)

Here I want to focus on the two most complex and interesting requirements: **3** and **5**, that comprise:

1. finding which are the valid positions that a Ring can move
2. finding any five in a rows.

#### Find valid moves algorithm

For the algorithm of finding which are the valid positions that a Ring can move, I tried an "intuitive, natural approach" (remember, Write the manual steps as comments or pseudo-code). The moving rules are as follows:

- You can move to any other direction as many spaces as you want (with restrictions, see below)
- You can only land on an empty intersection
- You cannot jump over intersections with a ring
- You can jump over tokens, but must immediately land over the next Empty space, and can only jump once.

With these restrictions, I implemented an algorithm that find the valid positions a ring can move to. The pseudocode would run as follows:

1. Iterate over every possible direction (checking first if it is valid) and for every next intersection that you land:

   1.1. If it is an empty intersection, we can add it to the list of valid moves.

   1.2. After the previous check, we need to test several conditions on the new intersection:

       1.2.1. If the intersection is Empty, recurse over that new intersection, but only on the direction but we have been following, and add any found valid moves to the list of valid moves.

       1.2.2. If the intersection is Empty but we have jumped, or there's a Ring, we need to stop following that direction

       1.2.3. If the intersection is Filled with a Token, follow that direction, mark the next ongoing recursions in that direction as "jumping", and add any found valid moves to the list of valid moves.

I implemented this and after several tests, I could check that this worked. However I really like to view my algorithms in a 180º view, and think about this kind of problem. In fact, this is a search problem (we need to search possible moves (solutions) in a space). More specifically, an **uninformed search problem**. And for that, I thought BFS algorithm (Breadth-First search) could work.

The main building blocks of a BFS algorithm are the following:

- A Node to embed an state as you progress through your search. And in this BFS we want to store several states: 
- A function that returns, given a node, which are valid its neighbors/next states. A next state is valid if:
    - The next state is an intersection with a Token (in which case we need to mark the next state as jumping).
    - The next state is Empty and we have not jumped.
    - The next state is Empty, and if we have jumped, the previous node must be a Token.
- A function that assesses if a node is a solution/valid move (easy, just if a neighbor is an empty intersection)

With these, I could apply a regular BFS algorithm and obtain the same solution as my first algorithm, but using a more generic approach. Both algorithms work and have the same performance, BFS is cleaner and generic to me, but the intuitive one can be more universally understood. You can implement BFS functionally, but usually you will find imperative implementations more commonly. I find functional approaches are more robust and easier to follow.

#### Detecting five-in-a-row in a board

For the algorithm of detecting five in a row in a board:
1. Iterate over every intersection with a Token, ~~and every direction~~ and the three orthogonal directions (Top, TopLeft, TopRight) (I striked the every direction because that was my first approach, then after giving it a heads up I found out I could optimize it).
2. Detect if a five in a row exists from that intersection and that direction (check the next five intersections and if there are five consecutive tokens of the same color.
3. If found, we add it to the solution and we need to add the opposite direction to a list of ignore directions for the intersections that comprise the solution.
4. BONUS: Optimization: For every direction that we have followed and we haven't found anything, we could store a list of the analyzed tokens. Those tokens for that given direction are not worth to analyze again, so we can store them in a ignore list to save some processing.

This way I could provide make an implementation of detecting a five in a row. See how I evolved the design of my implementation to make it easier to understand and more performant.