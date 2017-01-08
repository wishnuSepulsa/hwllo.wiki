GitHub Flavored Markdown
================================

*View the [source of this content](http://github.github.com/github-flavored-markdown/sample_content.html).*

Let's get the whole "linebreak" thing out of the way. The next paragraph contains two phrases separated by a single newline character:

Roses are red
Violets are blue

The next paragraph has the same phrases, but now they are separated by two spaces and a newline character:

Roses are red  
Violets are blue

Oh, and one thing I cannot stand is the mangling of words with multiple underscores in them like perform_complicated_task or do_this_and_do_that_and_another_thing.

Heading
------------------------
# The largest heading
## The second largest heading
### The second largest heading
#### The second largest heading
##### The second largest heading
###### The smallest heading

Fromating
------------------------
**This is bold text**

*This text is italicized*

~~This was mistaken text~~

**This text is _extremely_ important**

 Playing the blame game
----------------------

If you need to blame someone, the best way to do so is by quoting them:

> I, at any rate, am convinced that He does not throw dice.

Or perhaps someone a little less eloquent:

> I wish you'd have given me this written question ahead of time so I
> could plan for it... I'm sure something will pop into my head here in
> the midst of this press conference, with all the pressure of trying to
> come up with answer, but it hadn't yet...
>
> I don't want to sound like
> I have made no mistakes. I'm confident I have. I just haven't - you
> just put me under the spot here, and maybe I'm not as quick on my feet
> as I should be in coming up with one.

I am a robot
------------

Maybe you want to print `robot` to the console 1000 times. Why not?

    def robot_invasion
      puts("robot " * 1000)
    end

You see, that was formatted as code because it's been indented by four spaces.

How about we throw some angle braces and ampersands in there?

    <div class="footer">
        &copy; 2004 Foo Corporation
    </div>

Set in stone
------------

Preformatted blocks are useful for ASCII art:

```
             ,-. 
    ,     ,-.   ,-. 
   / \   (   )-(   ) 
   \ |  ,.>-(   )-< 
    \|,' (   )-(   ) 
     Y ___`-'   `-' 
     |/__/   `-' 
     | 
     | 
     |    -hrr- 
  ___|_____________ 
```


We all like making lists
------------------------
The above header should be an H2 tag. Now, for a list of fruits:

* Red Apples
  * Red Apples
  * Red Apples
    * Red Apples
      * Red Apples
        * Red Apples
          * Red Apples
            * And So on
    * Red Apples
* Purple Grapes
* Green Kiwifruits

A list of list :
1. List
  1. Normal List
    3. Another List
      9. Add tab but not ***nested***
        9. Add more and nested
        1. Seems like only 3 level for ordered list
          1. Seems like only 3 level for ordered list
        * Seems like only 3 level for ordered list
          * Oh wait, we can continue with `ol`
  2. Abnormal
  3. Really ?
2. Another List with ordered
  - Sub list ?
    * Back to number list
  1. Sub List
  * Sub List
9. Another List that skip and still ordered

Let's get crazy:

1.  This is a list item with two paragraphs. Lorem ipsum dolor
    sit amet, consectetuer adipiscing elit. Aliquam hendrerit
    mi posuere lectus.

    Vestibulum enim wisi, viverra nec, fringilla in, laoreet
    vitae, risus. Donec sit amet nisl. Aliquam semper ipsum
    sit amet velit.

2.  Suspendisse id sem consectetuer libero luctus adipiscing.

What about some code **in** a list? That's insane, right?

1. In Ruby you can map like this:

        ['a', 'b'].map { |x| x.uppercase }

2. In Rails, you can do a shortcut:

        ['a', 'b'].map(&:uppercase)



Table for two
-------------

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

| Command | Description |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |

| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |

| Name     | Character |
| ---      | ---       |
| Backtick | `         |
| Pipe     | \|        |

Crazy linking action
--------------------
This is a link ? [Link](https://pages.github.com/).

[This is a link ?](https://pages.github.com/).

This is boring link [Link](https://pages.github.com/ "This is boring link").

I get 10 times more traffic from [Google] [1] than from
[Yahoo] [2] or [MSN] [3] or [Bing] [bing link].

  [1]: http://google.com/        "Google"
  [2]: http://search.yahoo.com/  "Yahoo Search"
  [3]: http://search.msn.com/    "MSN Search"
  [bing link]: http://bing.com/    "This is the tooltip, in case you're wondering"