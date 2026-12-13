# Make Computing Fun Again
It's just a personal roadmap for me to teach myself CS,
it's just what **I personally** find fun to learn (you
may disagree with it and it's totally fine).


This is a Mid-down-top approach (Like as if that makes 
sense). It just means that I will start from a relatively
"high level" of computation and make my way down to bit level and then reconstruct my way back to the actual __High Level__. 



```mermaid
flowchart TD
  A[High Level] 
  B{Middle Level}
  B -->|we go here first| C[Low Level]
  C --> |then here| A
```


This involves formal CS , a lot of formal CS . You may ask why ? Well, because I like it and I'm writing this hence I have included it , and another reason is that it makes understanding things very easy, but thats just a secondary reason.

This will follow a theory backed practical approach. That means: 

```mermaid
flowchart LR
  A[Read Theory] 
  A --> B[Implement It]
  B --> |you fail to implement it| C
  C[Go in existential crisis]
  C --> |You try again|A
```

## Prerequisites

### 1) Have a useable environment
Use *nix. That's all , it will make the learning phase way way way way easier than if you try learning all of this on windows.

I suggest using linux,  get comfortable with the command line. The easiest way to get comfortable with the command line is to simply use it. 

Install a distro on a VM or bare metal if you are feeling adventurous, I suggest starting out with ubuntu because it's hard to break.

Things I suggest doing on it:

- Look up what MPD is and set it up.
- Search what "ricing" means in this context and do it.
- check out (r/unixporn) , yes it's 100% SFW.
- Learn about file permissions.
- Learn how to install and update packages using your terminal.
- Check out what a WM is and see which one you are using.
- Check out what "Arch Linux" is and why is it so revered in the community.
- Try reading the archwiki and try figuring out why people praise it so much.
- Try moving/copying files from one location to the another with only the help of the terminal.
- See what drivers are and why are they a pain in the ass in linux.
- See what does swap space mean and how can you increase it on your system.
- Find out who is this so called "super user".
- See what happens when you type `touch me` in the terminal (spoiler: linux touches you).
- Be comfortable in reading the permissions row when you type `ls -l`.
- Learn how the directories are arranged and how can you navigate between them.
- Check out tools like `more`,`less`,`grep`,`cat`,`diff`, `file` and wildcards.
- Look up how can you hide files in your directory.
- See the "kali linux" vs "parrot OS" debate and check both of them out by installing them. 
- See where is this standard input, standard output and standard error.
- Try typing `ps` on the command line and try reading the output.
- Write something in /dev/null.
- See what a bootloader is.
- Check out what UEFI is and what MBR is.
- Find out what systemd is.
- Find out your IP address and MAC address.
- Download a file from the internet using your terminal.
- Type `sudo tcpdump` in the terminal.
- See what "piping text" means.

#### Resources : 
- https://ubuntu.com/
- https://wiki.archlinux.org/title/Main_page
- https://google.com
- https://duckduckgo.com/
- https://youtube.com/
- https://kali.org/


#### Recommended approach

Google everything that you don't know. For example, if you don't know
how to setup a VM. Google (or better yet duckduckgo it, why you may ask ? google it.) , "how to setup VM with ubuntu" and follow a tutorial and then fill in the blanks which you don't know, like you may follow the searches with something like "what is a VM". 

#### Expected Outcome

The goal is not to remember everything , it's to get introduced to the fun (well, debatable) side of computing. 

### 2) Learn Formal Logic and combinatorics

It's a subset of discrete mathematics. Discrete mathematics as a whole
is quite important but these topics come up everyday (not only in 
computing but also in daily life).


Yes, formal logic. It may seem contrived on why formal logic is
something to study , it makes life very easy down the line. My 
personal experience after studying it was that it helped me make 
conclusions more accurately , be it about computers or life.


Combinatorics is one such subject which will haunt you throughout CS.
Whenever you think of "how many" kinda questions, combinatorics is 
involved. Eg) How many different numbers can I represent with this 8 
byte datastructure. So on and so forth. 

It's something which people skip over but it's actually the base of CS.

While you are at it learn some digital electronics too, read something
like [agner fog](https://agner.org/digital/digital_electronics_agner_fog.pdf). 
#### Resources : 
- Discrete
Mathematics
and Its
Applications By Kenneth H. Rosen


#### Recommended approach
Read and solve chapter 1 and chapter 6.


## Core 

### 1) Learn a system level programming language
Yes, learn a system level programming language , like literally rn. 

My personal recommendation is to start with C, just because
of the fact that it's quite simple to see the asm 
equivalent of the code which you wrote.It gets a little 
difficult with C++ for me.

Read [KnR C](https://en.wikipedia.org/wiki/The_C_Programming_Language) 
till chapter-4 (inclusive of chapter 4) and solve the 
exercises which are included. Then watch this amazing 
lecture on [pointers](https://youtu.be/zuegQmMdy8M?si=mIgCGWyZ4JSIuFwv) by FreeCodeCamp.
Continue reading till chapter-7 (again inclusive).

Note: You can leave out the algorithms which are included
in KnR , like quicksort etc. 

The best way to reinforce the concepts of a programming 
language is to make projects. Some projects which I
recommend:

- Make tool which takes a text file as input and convert
each character in it to it's ascii value and hex value.
- Make a clone of "cat" (for more info type `man cat` in 
your terminal)
- Make a clone of "wc" (for more info type `man wc` in 
your terminal)
- Make a clone of "tail"/"head" (for more info type `man 
head` your terminal)
- Make a clone of "echo" (for more info type `man echo` in
the terminal) 
- Tool to show different representations of a number,it 
should include decimal , hex , oct , binary(both big and 
little endian).
- Find out the max and min value a signed and an unsigned 
int can hold and reason it out mathematically for why is 
so. Similarly do it for the rest of the datatypes too.
See what happens when you overflow (google the term) the
datatype.
- Make projects which you like from [V3](https://github.com/Brist0l/Programming-Challenges/blob/main/v3/V3.png)
- Make a timer in C which notifies you when the time
elapses (hint: google what is dunst)


A few tips,
- Use only the standard C library and the POSIX libraries.
Avoid using external libraries which would automate the 
tasks for you to the point that you just call a function.
Implement the functions __yourself__.
- __Don't__ use AI to write the code , do your own research
first and if you don't understand something then __think first__ , take a pen and paper and draw it out (I'm serious). Now after doing this you would have shortlisted
gaps in your concepts , now use AI to reinforce the concepts.
- Don't fear being wrong , you will be challenged on your 
concepts at each stage of this roadmap. You need to carve
out the concepts to the absolute truth bit by bit (yes the
pun was intended).
- Use a text editor for writing C code such as neovim. 
Don't use any autocomplete or any linters to literally
hardcode your brain to write the whole lines of your with
your fingers. 
- Compile your code with `gcc -Wall -Werror -Wextra`, this
will turn on all warnings and treat the warnings as errors.
- Write the logic as if you are writing it for the computer
and write the code as if you are writing it for a human.
- Write down all your doubts in separate file, all of these
would be answered when we dig down even deeper.

---

Watch the video by mosh on [python](https://youtu.be/_uQrJ0TkZlc?si=eXT2WEDEeBezVoHw) till "comments" (around 
the 3hr mark). Even though python isn't a system language,
we will use it for scripting and automation.

At this point , it would be a good practice to see how much
python does "under the hood" , like handling strings or
automatically managing the memory.

### 2) Learn some formal Computer Architecture

Why ? Cuz it's a very good point to flex upon others and
another reason is that it helps you understand whats 
happening inside the computer. 

You can refer [this amazing](https://www.youtube.com/playlist?list=PL-8LShlBMIjUuI9beQJHZUF14we25NToB) playlist
by IIT KGP on COA. Watch it till cache memory.

Now is a good time to see the actual assembly of the
C code which we used to write. Write a very basic program(
like just declare 2 variables and add them and print
the result). Compile it like `gcc -S -O0 -masm=intel
-fverbose-asm main.c -o main.s` . Google what each of
the flags mean and `cat` out the ".s" file and try
reasoning out what's happening.

--- 

##### Self promotion
Now is a very good time to read one of my articles on 
[COA-1](https://medium.com/@brist0l/full-ug-level-coa-for-exams-100-clickbait-part-1-bc66a8d892ea)
and [COA-2](https://medium.com/@brist0l/full-ug-level-coa-for-exams-100-clickbait-part-2-fef7fd7a8a45)

---

Now is a good point to dive into exploitation (pls imagine
an evil laugh), and to be specific introduction to binary
exploitation (pls imagine even more evil laughs).

#### Binex (short for binary exploitation) discourse - 1
Start reading [Hacking the art of exploitation](https://en.wikipedia.org/wiki/Hacking%3A_The_Art_of_Exploitation).
You should breeze till 0x250 , spend time there . 
Understand each and every line and run every gdb command on
your own computer, gdb is a very very handy tool which is
gonna be used ahead too. Start learning to read x86.

If you read that section properly then the rest of chapter
should be "relatively" easier as the same tools are being
used but for analysing slightly different contexts.

Leave the 0x280 section as of right now, we will read it 
later.

Now start with reading 0x310-0x330. Read it nice and slowly
. It's really well written and shows everything under the
hood. 

There would still be unanswered doubts which you have, but
worry not. They will all be cleared piece by piece as we
move forward.

__note__ : you would need to compile the code given 
in this book with the flags `-m32 -fno-stack-protector 
-g -O0 -no-pie` , again google what all of these flags 
mean.

---

##### Self promotion

Now is a very good time to read one of my articles on 
[buffer overflow](https://medium.com/@brist0l/how-the-order-of-declaring-variables-affect-a-c-binary-5100bd5bc2c6)

---


__disclaimer__ : Reading and understanding all of this 
might cause brain damage, more brain damage inducing topics
will be discussed further. Proceed with caution.

__project idea__ : make a custom assembly interpreter in C

Now might also be a good time to read into [makefiles](https://makefiletutorial.com/).
This amazing tutorial is an amazing read.

---

#### Addition Curiosity 

These sections are just made for more curiosity , it's not
a necessity to complete them to proceed further.

Read [Dive into systems](https://diveintosystems.org/)

---


### 3) More linux (yum yum)

Let's now make your living space (hopefully) into a better
place. Let's automate stuff,remember the python which you
learnt in section-1 , let's put it to some good use.

- Make a utility which shows your "todo" whenever you 
open your terminal.
- Make a utility which automates adding songs to your mpd daemon
- Make a program which sends you email when your CPU is working like crazy
- Try implementing a progress bar, like you see in pacman
- Make a tool which converts a text file to gibberish and 
it can also decode that gibberish back into the original 
content
- Make a server and a client using `sockets` and send 
content from `/dev/random`
- Try making a simple `make`
- ~~Make a program to download and compile the OSTEP PDFs 
in order~~ (do it when you reach the Operating system's 
section for maximum fun)

__note__ : Just implement these projects at a "high" level.
i.e. you needn't rebuilt the TCP/IP protocol from scratch 
while you are making the server-client programs. Have fun
in exploring and building projects like these, be curious.

#### Linux wargames discourse - 1
Now is the time to attack...the linux machines. Play some
CTFs now.

Become a [bandit](https://overthewire.org/wargames/bandit/). 
Solve and document the levels without outsourcing your
brain to AI.

__disclaimer__ : This __WILL__ take time and respect that 
fact and __GIVE__ it time.

### 4) Get your hands dirty with __hacking__

First and foremost read the [how to be a hacker guide](http://www.catb.org/~esr/faqs/hacker-howto.html).

We will dive into it head first, and what's a better way
to dive head first.....into concrete. So why not start with
binex again (ikr,yay!).

#### Binex discourse - 2
Watch and make notes and solve side by side the best of 
the best playlist ever made on this topic by [LiveOverflow](https://www.youtube.com/playlist?list=PLhixgUqwRTjxglIswKp9mpkfPNfHkzyeN)
till 0x14.

__disclaimer__ : you will be wanting to bash your head in 
a wall,but always remember why bash when you can fish (yea
bad shell joke).

GOT/PLT tables would be the most challenging topics till 
that video. We will dive deeper into that later.

Now if you hadn't had enough with binex, let's change
topics.

Start with [pwn college](https://pwn.college), complete 
- White Belt 
- Linux Luminarium
- Computing 101
- Playing with Programs
- Orange Belt

If you get frustrated during solving Orange belt, you can
smash your head on some challenges from [pwnable kr](https://pwnable.kr/) , they have some challenging CTFs.
Solve the problems under "Toddler's Bottle".

If you get frustrated during solving pwnable.kr , you can
smash your head on some [leviathan](https://overthewire.org/wargames/leviathan/)
,this is comparatively easier than the above two platforms.

Or if you want to explore something else then you can look
into [natas](https://overthewire.org/wargames/natas/),
which dives into web exploitation, pwn.college will arm
you enough to *get started*  with  natas.

Well so if that ain't enough brain damage , then let's 
continue further.

### 5) Operating Systems (The fun part)

Now is a good time to make that python tool to compile
the OSTEP PDFs into one, do that and __read the first
two steps of [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/)__, i.e. Virtualization and Concurrency. We will
cover the rest further down in the roadmap.

Now would also be a good time to make ambitious projects
(pretend that I am smiling in an evil way).

- Emulate CHIP-8 , use C to write it's core emulation logic
and use something like SDL for IO/Graphics/Sound. Read this
excellent article on [CHIP-8](https://tobiasvl.github.io/blog/write-a-chip-8-emulator/)
- Make a disassembler for the nintendo gameboy.
- Emulate the nintendo gameboy.
