Title: Playing With Freenet
Published: 2026-12-29
Tags:
 -articles
Lead: Now that freenet 1.0 is out, I thought it was time to investigate what it offers.
Announce: [fedi, bluesky]

Fedi: https://fed.interfree.ca/notes/avcq11gt40rzynty
Bluesky: https://bsky.app/profile/fastfinge.interfree.ca/post/3n5tiib2pws2x
---

Freenet promises a completely distributed network, where anyone can host without needing a server, all communication is encrypted, and anyone can create an app or website.  On top of that, they've done at least some thinking about moderation. Channels can have people banned, you can block people, and you don't have to mirror or host things you're not using yourself.  If nobody is using something, it slowly falls off the network.

Accessibility is okay in most of the default apps. Not perfect, but fine. However, the protocols are fully open, documented, and easy to develop for.  Once you're running a freenet node, apps can be written to interact with anything using any technology you want.  

The primary problem this solves for me is having another forge that's federated, and isn't GitHub. I have accessibility and philosophical issues with codeberg, but it was the only other option, really.  So I've now mirrored all of my public repos to hive on freenet, and placed a link at the bottom of every project's readme.  

As well, if you want an IRC gateway to river, the default freenet chat app, [that now exists](https://github.com/fastfinge/river-irc-gateway). 

This website is now also available on freenet, via the link on the footer.  

It's extremely early days yet, though. But if you want to find me, you can find me via @fastfinge on radica once you install freenet, and FB5tNuSq23W7MxBPhnJkne8zCPVoXtL5AmHvyZ7is2sW on hive. 

The only reason I still depend on GitHub is because I can't install the freenet runner for CI/CD. KVM is off on my host, and I need a pair of eyes to get it on in the BIOS.