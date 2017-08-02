1.a **Heap pointer (address=208)**

| FROM Heap          |
| ------------- |
| log 8+8=16    |
|g 32+8=40|
|w 32+8=40
|Wheel 12+8=20|
|Wheel 12+8=20|
|Wheel 12+8=20|
|Wheel 12+8=20|
|car 24+8=32|

1.b The roots are **car** and **log**, they will be processed in the order they were created. **wheels** are not root pointers.

| TO Heap          |
| ------------- |
| log 8+8=16 |
| Wheel 12+8=20 |
| Wheel 12+8=20 |
| Wheel 12+8=20 |
| Wheel 12+8=20
| car 24+8=32

2.a **Prolog rules** 
```
user(@sam).
user(@richard).
user(@jamie).
user(@brock).
user(@alex).
user(@katie).
user(@tony).

follows(@sam, @jamie).
follows(@sam, @brock).
follows(@sam, @alex).

follows(@richard, @sam).
follows(@richard, @jamie).
follows(@richard, @tone).
follows(@richard, @katie).

follows(@jamie, @alex).
follows(@jamie, @katie).

follows(@brock, @richard).

follows(@alex, @sam).
follows(@alex, @tony).
follows(@alex, @jamie).

follows(@katie, @brock).
follows(@katie, @alex).

follows(@tony, @richard).
follows(@tony, @katie).

tweet(@sam,tw1,[my, first, tweet]).
tweet(@richard, tw2, [prolog, is, awesome]).
tweet(@jamie, tw3, [i, like, prolog]).
tweet(@brock, tw4, [twitter, was, first, conceived, at, nyu, by, an, undergraduate, student]).
tweet(@alex, tw5, [developing, twitter, using, prolog]).
tweet(@katie, tw6, [have, a, good, day]).
tweet(@tony, tw7, [i, like, apples]).

retweet(@sam, tw3).
retweet(@tony, tw3).

feedhelper(U,F,M,I) :- follows(U,F), tweet(F,I,M).
feedhelper(U,F,M,I) :- follows(U,F), retweet(F,I), tweet(_,I,M).

feed(U,M) :- uniquefeed(U,O),remove_ident(O,M).
uniquefeed(U,R) :- setof([I,F|M],feedhelper(U,F,M,I),R).
remove_ident([],[]).
remove_ident([[_|Y]|T1],[H2|T2]) :- Y=H2,remove_ident(T1,T2).

search(K, U, M) :- tweet(U,_,M), member(K, M).

isviral(S,I,R) :- tweet(S,I,_), follows(R,S).
isviral(S,I,R) :- retweet(U,I), follows(R,U), isviral(S, I, U).

isviral(S, I, R, 1) :- tweet(S,I,_), follows(R,S).
isviral(S, I, R, M) :- retweet(U, I), follows(R,U), N is M-1, isviral(S, I, U, N).

```
2.b **Prolog Queries**
```
follows(U,@sam).
tweet(@sam,I,M).
retweet(U,tw3).
feed(@sam,M).
search(like,U,M).
isviral(@sam,tw1,@alex).
isviral(@jamie,tw3,@alex,2).
```
3.a **Reordered facts:**
```
foo(roberta). 
foo(ashwin).
hello(roberta).
hello(brock).
hello(john).
world(roberta).
world(ashwin).
```
3.b The original ordering of the facts would cause the interpreter to backtrace from the goal(X) query. But after reordering the facts each of the variables will bind to correct value in the first try and hence there will be no backtracing.

3.c After the interpreter tries hello(ashwin) it fails, which means that the sub2(X) also fails. However, since the interpreter can not try and go back to try unifying sub1(X) with roberta due to the (!) cut operator, the subgoal sub1(X) can never be satisfied causing goal(X) to fail.

3.d The unification of X to ashwin fails for hello(X) causing the program to backtrack. Since the unification to roberta is the only one that satisfies hello(X) and foo(X), roberta will already be unified to X by the time the interpreter reaches the cut operator.

4.a **Unification**
    1. Unification isn’t possible: d and c are different functors
    2. Unification isn’t possible: (infinite recursion)
    3. Unification is possible: X= 4 A= 2 B= 7 D= C
    4. Unification is not possible: A cannot be bound to different values.
    5. Unification is not possible: 2 and 8 do not unify.
    6. Unification is possible: X = e(f(6, 2), g(8, 1)).
    7. Unification is possible: X = f(6,2)
    8. Unification is not possible because the functors have different arity.
    9. Unification is possible: X= 1 Y= 2
   
