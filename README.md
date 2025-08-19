# A OpenWrt LuCI Web UI for the LMAP daemon

The [IETF LMAP working group](https://datatracker.ietf.org/wg/lmap/charter/) standardizes a measurement system for key performance metrics in large-scale broadband networks spanning network devices such as home routers, set-top boxes, and modems. The [LMAP daemon](https://github.com/schoenw/lmapd) is the proof-of-concept application which would run on these end-user network devices, responsible for running measurements and communicating the results back to a central collection repository.

[OpenWrt](https://openwrt.org/start) is a lightweight Linux firmware intended specifically to run on network devices.

This project has two major objectives: 
* Cross-compile the current LMAP daemon, which is written in C for more "complete" UNIX systems, to run on OpenWrt. This would allow LMAPD to target a much larger proportion of its intended audience.
* Create a simple web UI to allow configuration of the LMAP daemon for end-users. For this, we leverage the [LuCI web suite](https://openwrt.org/docs/guide-user/luci/) offered by OpenWrt.
