At the risk of writing a whole bunch of self-indulgent drivel, I wanted to start the dev log by talking a bit about my goals and motivation for this project. So, here goes!

# Sputter as an engine: On building from scratch

## Point 1: It's just how I want to work

I'm lucky enough to have a rad and fulfilling job as a gameplay engineer at a major games studio. I get to serve a community I deeply care about and work with a whole bunch of people I've long admired from a distance. It's some kinda miracle that I've landed where I'm at and younger me would be ecstatic to know where my career has taken me.

Like many sizable AAA games teams we're using a well established, industry-standard game engine to do our work. I appreciate the value of that decision in my day-to-day tasks and understand that, despite whatever pain points we encounter, the project has benefited tremendously from not having to bootstrap foundational tech and software from the ground-up.

However!

I'm a programmer first. My foray into coding started pretty young, and at a time when that was unusual and resources were scarce (I'm getting old I guess). What kept me going and what maintained my interest in software development was the dream that I could one day make games. The more I explored, the more I fell in love with learning about all of the nitty-gritties that go into making games `Tick()`. It's that drive which inspired me to go down technical rabbit-holes that have been deeply rewarding over the course of my academic and professional careers.

I like writing real code that does real things. I like algorithms and data structures, I like thinking about memory management and solving interesting problems. I love having a complete mental model of the code base I'm working with, and I like feeling like I'm improving my core competency as a software engineer by writing lots of code and trying to be thoughtful about it. I don't think I always *excel* at this, but there's only one way to improve, right?

In the past I've tried starting up side projects in Unreal, in Unity, in Godot and each time I felt a bit robbed of the chance to make basic decisions about how I wanted to do things. The OSS engines which theoretically offer more control and customization take ages to compile and the time spent acquainting myself with their general-purpose functional components is time I'd rather spend writing simpler, specialized versions that I can quickly grok and debug. The friction that comes with having to spelunk through code paths that are completely unrelated to my own use cases and requirements is a big source of frustration for me.

I completely understand that going this route is going to take a lot more time compared to leveraging others' work, but I've found in the past that it's difficult for me to maintain motivation on a project when I'm not doing a lot of the technical legwork myself. Finishing gamedev side projects has been elusive for me, and I'm really hoping that removing this kind of friction will help, alongside a few other guidelines I've put in place for this project:
- [Build the engine with a specific game in mind](https://geometrian.com/programming/tutorials/write-games-not-engines/).
- When starting from scratch, keep the scope of the target game *really* small. Scope up once the foundations are laid out and engine development can be more iterative.
- Figure out how to make something polished and compelling within the scope of my existing skill set. I'm not an artist, and I won't pretend to be.

Only time will tell if this works out I suppose, though I'm encouraged so far by what's been gradual but meaningful progress!

A few quick and final notes on this topic and the state of the code base at the time of this writing, in case anyone decides to have a look around or even contribute: 
- I started work on this repo well before adopting a "from scratch" approach, so there are a few third-party dependencies. I do intend to eventually replace them with home-grown alternatives.
- I encountered the [Handmade Network](https://handmade.network/) a few months back. After absorbing way too many hours of member content, I was left questioning a lot of practices that I've held dear for quite some time. I've since been using Sputter as an outlet for experimenting with different paradigms and patterns, which has been awesome and thought-provoking, but has also created a bit of a mess. My focus right now is on completing a game, but once I'm satisfied with the state of the game itself I expect to either throw this whole codebase away and start anew or take on an ambitious refactoring adventure.

## Point 2: Determinism-first

Part of the difficulty of using established engines for the sorts of projects I'm interested in is that none of them (that I could find, anyway) were built with strict determinism in mind. When I say "strict determinism" I mean bit-level consistency in simulation state across machines and architectures for lock-step multiplayer implementations. I could opt to rely on IEEE standards for floating point representation, but I'm averse to the class of debugging nightmares highlighted in [Glenn Fiedler's excellent blog post on the topic](https://gafferongames.com/post/floating_point_determinism/). So, I want to work in an engine where fixed point numerical representation is a real option across all of the relevant subsystems.

There are of course games that have accomplished this inside of Unreal and Unity, and there's a [great-looking rollback netcode plugin for Godot](https://www.snopekgames.com/tutorial/2022/rollback-netcode-godot-part-2-getting-started-godot-rollback-netcode-addon), but at that point I'm back in the territory of having to conform to larger, generalized frameworks, and that's just not what I want out of my hobby projects.

# PaddleArena: finding the intersection between Pong and fighting games

I've probably already written too many words for a single devlog post so far so I'll just keep this brief: I love fighting games, and Pong is a nice, achievable project for bootstrapping an engine.

Intentional FG/Pong hybrids are not a new thing (see: [Windjammers 2](https://store.steampowered.com/app/1114290/Windjammers_2/)), but I still like the challenge of distilling the best parts of fighting games into a very simple gameplay format. I don't want this project to just be an exercise in "build a game, any game." I'd like to figure out how to achieve what it is I love so much about fighting games in the first place, which is the real and intimate human connection between opponents. When combat is implemented well, it's a conversation between the folks engaged in that combat. There's a certain intimacy that comes with that glimpse into your opponent's mind, strategy and emotional state. It's a beautiful thing, and Pong seems like a reasonable place to start exploring that kind of meaningful inter-player interaction as a primary tenet of a game's design.

# lol thanks

If you've gotten this far, thanks for wading through my braindump! I really wanted to put my core motivations for this project to text, if for no other reason to have a place to look whenever those inevitable moments come when it needs refreshing. For what it's worth, I'll try and keep future updates succinct and focused on the actual game's progress!