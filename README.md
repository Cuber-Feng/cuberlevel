<img src='./web_icons/grade.png'>

# Cuber Score

> A new marking system for cubers, which is to show a cuber's ability for all official WCA events.
>
> Database Last Updated: Jul-11, 2025

## This repository is archived, I created a new one.

Go to [cuberlevel2](https://github.com/Cuber-Feng/cuberlevel2).

When I first created this repository, I was a Yr-2 student. At that time I can only make a website by pure HTML+CSS+JS, and I cannot figure out the leaderboard. But the project still got tons of likes from the community. So far I learned more advanced techniques (React, Electron, etc.), so a new project was created. Also I would say many thanks to Claude, ChatGPT and Gemini, they helped me a lot. I can not imagine how I can debug without such excellent tools (I don't do pure vibe coding, I understanded every line of my code before I committed it).

How time flies! I am going to graduate. I don't know how I will feel when I recall my university life after 10, 20 or even more years. What I will still remember in the future? Maybe my ex? Annie Wang is the angel in my life, although we broke up because some conflicts (religion, Traditional Chinese Medicine, ...). 

Anyway, today is a good day to die. I am appricated. ([reference](https://en.wikipedia.org/wiki/A_good_day_to_die))

-- Cody Feng, Nov-28, 2026

---
(this is the perfect version by Grammarly)

When I first created this repository, I was a Year 2 student. At that time, I could only make a website with pure HTML+CSS+JS, and I couldn't figure out the leaderboard. But the project still got tons of likes from the community. Since then, I've learned more advanced techniques (React, Electron, etc.), so I created a new project. Also, I would like to say many thanks to Claude, ChatGPT, and Gemini; they helped me a lot. I can not imagine how I could debug without such excellent tools (I don't do pure vibe coding; I understood every line of my code before I committed it).



How time flies! I am going to graduate. I don't know how I will feel when I recall my university life after 10, 20, or even more years. What will I still remember in the future? Maybe my ex? Annie Wang is the angel in my life, although we broke up because of some conflicts (religion, Traditional Chinese Medicine, ...). 



Anyway, today is a good day to die. I am appreciated. ([reference](https://en.wikipedia.org/wiki/A_good_day_to_die))

## How does the marking system work?
- It based on both the rank and the result. For the result, I use single result for 4 blindfolded events, while average result for others.
- It will generate serval boundary points for every event.
  - e.g. for `3x3x3 Cube`
  
  | Boundary Point  | Result  | Score |
  | --------------- | ------- | ----- |
  | World Record    | 3.91    | 100   |
  | Top 0.1% or WR3 | 6.67    | 95    |
  | Top 1% or WR10  | 8.58    | 90    |
  | Top 5% or WR50  | 11.22   | 80    |
  | Top 10%         | 13.27   | 70    |
  | Top 20%         | 16.67   | 60    |
  | Top 50%         | 28.74   | 50    |
  | The Slowest One | 8:45.07 | 40    |
  
- And different boundary points have their corresponding score. The cuber will get a score between two boundary points where he or she is in.
  - e.g. If your `3x3x3 Cube`'s PR is `9.90`, which is `(8.58+11.22)/2`, then your score is `85`.
- The Code (For score calculation)
```js
getGrade(result = -1) {
    if (result == this.wr)
        return 100;
    else if (result <= this.top01)
        return 95 + (this.top01 - result) / (this.top01 - this.wr) * 5;
    else if (result <= this.top1)
        return 90 + (this.top1 - result) / (this.top1 - this.top01) * 5;
    else if (result <= this.top5)
        return 80 + (this.top5 - result) / (this.top5 - this.top1) * 10;
    else if (result <= this.top10)
        return 70 + (this.top10 - result) / (this.top10 - this.top5) * 10;
    else if (result <= this.top20)
        return 60 + (this.top20 - result) / (this.top20 - this.top10) * 10;
    else if (result <= this.top50)
        return 50 + (this.top50 - result) / (this.top50 - this.top20) * 10;
    else if (result > -1)
        return 40 + (this.slowest - result) / (this.slowest - this.top50) * 10;
    else
        return 0;
}
```
