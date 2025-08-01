## Why netstat -ab still slaps in 2025
Everyone’s out here showing off Burp Suite configs and flashy toolkits, but sometimes the most underrated stuff is already sitting in your machine.
netstat -ab is one of those commands people forget about. Been around forever, but still one of the fastest ways to figure out what’s really going on with your network.
This isn’t some “beginner tip” post. I actually use this, regularly.
What it does is simple:
netstat -a shows all active connections and listening ports
-b shows you the executable responsible for each one
You need admin rights to see the binaries, but that’s expected — you’re asking the OS to show which process owns which socket.
So why use it? Because when something's acting weird — maybe your dev server isn't launching, or you see traffic you don’t recognize — netstat gives you answers fast.
Example: Last week, I was running a Rails app, and port 3000 was blocked. Checked running processes, nothing obvious. netstat -ab showed Postgres was holding on to it. Killed the process, problem solved. Took five seconds.
I’ve also used it to spot random outbound connections I didn’t expect. It’s clean, no setup, no installs. Just raw info from the system.
People love talking about "visibility." netstat gives you exactly that, without the overhead.
You won’t hear influencers hyping this kind of stuff, but if you care about what’s really happening under the hood, this is a command you should know cold.
Might write more posts like this — just raw, reliable tools I actually use. Thinking of covering whois, tracert, maybe arp next.
