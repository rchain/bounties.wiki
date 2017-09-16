## Latest Community Debriefs
  - [RChain’s youtube channel](https://www.youtube.com/channel/UCSS3jCffMiz574_q64Ukj_w)
## August 23rd
  - [ - Introduction: Welcome our new COO, Kenny Rowe.](https://www.youtube.com/watch?v=0BCsJHJClXk)
  - [ - Medah is going to be helping with Project Management.](https://youtu.be/0BCsJHJClXk?t=2m59s)
  - [ - Ed gives organizational updates](https://youtu.be/0BCsJHJClXk?t=4m36s)
  - [ - Greg and Mike give in-depth updates on LADL](https://youtu.be/0BCsJHJClXk?t=7m15s)
  - [ - Greg gives updates on phlogiston modeling + discussion](https://youtu.be/0BCsJHJClXk?t=16m47s)
  - [ - Casper Standup from 8/21 as referenced](https://www.youtube.com/watch?v=wTP5JQ8BVFU)
  - [ - Co-op updates: Bronko gives demo for membership sign on](https://youtu.be/0BCsJHJClXk?t=40m)
## August 23rd
  - [ - Introduction: Welcome our new COO, Kenny Rowe.](https://www.youtube.com/watch?v=0BCsJHJClXk)
  - [ - Medah is going to be helping with Project Management.](https://youtu.be/0BCsJHJClXk?t=2m59s)
  - [ - Ed gives organizational updates](https://youtu.be/0BCsJHJClXk?t=4m36s)
  - [ - Greg and Mike give in-depth updates on LADL](https://youtu.be/0BCsJHJClXk?t=7m15s)
  - [ - Greg gives updates on phlogiston modeling + discussion](https://youtu.be/0BCsJHJClXk?t=16m47s)
  - [ - Casper Standup from 8/21 as referenced](https://www.youtube.com/watch?v=wTP5JQ8BVFU)
  - [ - Co-op updates: Bronko gives demo for membership sign on](https://youtu.be/0BCsJHJClXk?t=40m)
## August 16th
  - [ - Intro - Private sale updates](https://youtu.be/XsGpUDxDsvk?t=1s)
  - [ - Lisa explains the financial forecast](https://youtu.be/XsGpUDxDsvk?t=4m32s)
  - [ - Mike and Greg updates on LADL algorithm](https://youtu.be/XsGpUDxDsvk?t=25m57s)
  - [ - Joseph Denman and Greg working a lot of cost model ](https://youtu.be/XsGpUDxDsvk?t=38m32s)
  - [ - Griff does demo for storage layer ](https://youtu.be/XsGpUDxDsvk?t=57m9s)
  - [ - Timm gives a demo on the fuzzer ](https://youtu.be/XsGpUDxDsvk?t=1h21m33s)
## August 16th
  - [ - Intro - Private sale updates](https://youtu.be/XsGpUDxDsvk?t=1s)
  - [ - Lisa explains the financial forecast](https://youtu.be/XsGpUDxDsvk?t=4m32s)
  - [ - Mike and Greg updates on LADL algorithm](https://youtu.be/XsGpUDxDsvk?t=25m57s)
  - [ - Joseph Denman and Greg working a lot of cost model ](https://youtu.be/XsGpUDxDsvk?t=38m32s)
  - [ - Griff does demo for storage layer ](https://youtu.be/XsGpUDxDsvk?t=57m9s)
  - [ - Timm gives a demo on the fuzzer ](https://youtu.be/XsGpUDxDsvk?t=1h21m33s)
## In Other News
  - [Welcome Kenny Rowe!](https://medium.com/rchain-cooperative/welcome-kenny-rowe-c120ac55b404)
  - [In this section of the last hangout 8/30 HJ demonstrates the process](https://youtu.be/7Li4g4qDF6M?t=23m58s)
## In Other News
  - [Welcome Kenny Rowe!](https://medium.com/rchain-cooperative/welcome-kenny-rowe-c120ac55b404)
  - [In this section of the last hangout 8/30 HJ demonstrates the process](https://youtu.be/7Li4g4qDF6M?t=23m58s)
## More Information
  - [slack.rchain.coop](http://slack.rchain.coop/)
  - [Github/rchain/members](https://github.com/rchain/Members)
  - [community debrief](https://www.youtube.com/channel/UCSS3jCffMiz574_q64Ukj_w)
## More Information
  - [slack.rchain.coop](http://slack.rchain.coop/)
  - [Github/rchain/members](https://github.com/rchain/Members)
  - [community debrief](https://www.youtube.com/channel/UCSS3jCffMiz574_q64Ukj_w)

----

automatically converted using:

```{javascript}
var sectionHead = section => $(section).find('h2').text()
var links = part => $.map($(part).find('a'), anchor => ({text: anchor.text, href: anchor.href}))
var pgInfo = $.map($('tr'), section => ({hd: sectionHead(section), links: links(section)})).filter(info => info.hd > "" && info.links.length > 0)
var flatten = xxs => xxs.reduce((acc, xs) => acc.concat(xs))
var mdBySec = pgInfo.map(section => ["## " + section.hd].concat(section.links.map(a => `  - [${a.text}](${a.href})`)))
var markdown = flatten(mdBySec).join('\n')
$('body').append('<pre id="markdown">TODO</pre>')
$('#markdown').text(markdown)
```
