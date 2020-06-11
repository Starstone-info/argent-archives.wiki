Starstone here, I'll try and give you some tips and hints about how we set up the site, and how we're still running it.

1. Try and find some trusted people to build and run the site with. It's not something you can do totally on your own, and it helps to have a few (but not too many) people helping out. People will tire of running a site, their lives will change, or they just need a break. All reasons to have more people around to help out.
2. Choose a platform or framework to build your site upon. Of course you can make everything from scratch, but there are plenty of options these days to help out and save you work.

    For the AA, we chose Drupal at the time, because it seemed like a good fit, it had (and has) a lot of modules you can add to the site and add functionality (so you don't have to build everything yourself). Also, it meant my less technical co-workers could (and can) do a lot of the configuration through the interface of the site, and you don't need to write code for *EVERYTHING*. For example, a lot of the early work on the site was putting together the "content types" for the site, figuring out which bits of information we wanted for, say, a character or a guild.

    And that totally worked, it just didn't look as nice at the start. But only after that was finished, I added all the styling and display options and the little bits of needed code to the pages.

    The only disadvantage with Drupal (looking back) is that it turned out to be really bad with compatibility across major versions. We started on Drupal 5, and we're still on that version, as upgrading even to Drupal 6 would be a major undertaking (we possibly had modified just a couple too many of the modules we added, and also some of the base modules), let alone upgrading to Drupal 7 or 8 (and Drupal 9 is already announced).

    Also, I (and the others) had to pick up Drupal from scratch. We bought a book (PDF) on Drupal to help out, the internet helped somewhat (over the years more info has appeared, but this was in 2007), I did (and do) have experience both with software development (I've been working in IT since 1986) and building my own CMS (I wrote the software that ran the intranet at the corporation I worked at), and my co-builder was pretty handy in working with the non-code parts of the site (she's one smart cookie, and has plenty experience with various software packages and data modelling).

3. Make a plan up front. We (the people setting up the AA back in 2007) had a pretty clear plan of what we wanted: characters, guilds, stories (blog posts reworked as Adventures), news, events, images.

    Easy linking between those; we considered using Wiki software at first, as the easy "web" of links between all the things you see on, say, Wikipedia, was a great inspiration; luckily there was a Drupal module for that. I did try a brief prototype with Wiki software before we went for Drupal, but that didn't quite work for what we wanted.
Polls were added because they were a default feature of Drupal, and thus very easy to set up.

    Later on, we added advertisements, friend lists, noticeboards, and iterated on some things (adding image galleries, for example, and adding the option to link adventures and images to news and events).

    We also removed things, like upvoting on posts, counting (and showing) views of content, and easy reporting of content. The first two tended to turn into "popularity contests" and the last gave us more work than we felt able to handle. We also fiddled with things like the sort order on the front page, reverting to "newest X" instead of "most recently changed X", once again because people were trying to keep "their" content on top.

    I think we set up the basic framework of the site over two or three Sunday afternoons, at the house of one of my co-conspirators (she lives in the same city as I do), with Alabast on Skype (or whatever we had at the time) for consultation (he lived in Norway at the time, the other two of us live in the Netherlands). In between and after there was a lot of fine tuning and working out the design and the "harder" bits of custom code and layout.

4. Have someone technical on board. This has always been me for the AA; we tried adding another person a couple of times, but that didn't work out. One of them turned out to be less trustworthy than we'd hoped, and also left a bit of a "technical" mess that I needed to clear up afterwards. Other people turned out to not have the time or skill to help out properly, or were (in the end) just not "into it" enough. 

    It would be good to have a second (or third) technical person though, at one point the AA was down for a while because it broke and my RL (paying) job and life just didn't allow me to spend the time needed to get things working again.

5. Take your time. We put together the first version of the site in something like a month or two, starting with the basics, inviting a couple of people we knew were interested (and often were friends), and going through what you might call an "alpha" and "beta" phase (though we never really labeled it like that) before opening up the site for the world and announcing it the the Argent Dawn community at large.

6. Figure out how you're planning to host the site, and what costs are connected with that. That's at least:
    1. A domain name, for $10-15/year, less for the first year if you find a sale.
    2. Some place to host it. This can be cheap-ish "shared hosting" until you get too many visitors. The AA did fine as just one more site on my $6/month hosting account, until we got too popular.
    3. Figure out what you're doing with e-mail, as these days getting mail safely into user mailboxes (and not marked as spam) can be an issue.
    4. Keep an eye at what's included any hosting packages. I'd always go for something with "unlimited bandwidth", keep an eye for any offer that charges extra in case of using more than their allowance. Try to prevent surprises.
    5. Possibly an SSL certificate, though the AA is happily using a free certificate from  https://letsencrypt.org/

7. Realise that a site like this might become a success. Decide on who's paying for the hosting, etc. For the AA, I am paying out of my own pocket. Total costs for the AA is about EUR 250/year at the moment, mostly because we're the size we are. The first years, hosting was hiking along with that $6/month hosting I already had for my other projects + private site, and we had our project and support discussions as one of the 3 projects on a Basecamp I was running (Basecamp was an early Cloud solution for project management, it's still around and still good). Costs went up when we needed to get better hosting (a VPS in our case) and I wanted a back-up "somewhere else" (on a separate storage account).

    Our number of users fluctuates. Last month, it was 15K unique users (according to Google Analytics), over the last year it ran from 11K to almost 17K (with the launch of BfA).

    We've vaguely considered a PayPal donation button, Patreon, and I've looked briefly at https://ko-fi.com/ and other options. 

8. The AA doesn't have a forum, which is on purpose. There are plenty of them already: the Blizzard forums, a bunch of private forums, etc. A forum means moderation, which means more work. Decide if you want that, and if it's needed.

9. For moderation, we have a private Discord to chat in, and a separate one for chatting with "reporters" (probably could be one and the same, but we have two for #reasons). I've considered having a public discord for our users, but see the topic on having a Forum above.

10. We aim to be all (or mostly) in-character on the site, so we stress the in-game, in-character bits more than the out-of-game, out-of-character bits. Of course there always will be a mix, but on the site, you won't find tips about quests, about "official" lore, or about the latest patch, apart from how those things might affect people in-game, from an in-character perspective. There's plenty of sites for lore and tips, ours isn't one of those.