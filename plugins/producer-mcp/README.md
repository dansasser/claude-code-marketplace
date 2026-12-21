# Producer MCP

Connect Claude Code to the [Producer MCP server](https://github.com/AceDataCloud/ProducerMCP) for video and audio editing. Generate a draft track, extend an existing track, or separate vocals and accompaniment. Audio processing uses the metered Ace Data Cloud API.

## Setup

Install [uv](https://docs.astral.sh/uv/) and make `ACEDATACLOUD_API_TOKEN` available in the environment that launches Claude Code. Install `producer-mcp@dansasser-marketplace` from this marketplace. In Claude Code, open `/mcp` to confirm the Producer server connects and lists its tools.

## Review a draft soundtrack

1. Describe the scene and ask for one draft track, or provide an authorized track for stem separation.
2. Keep the returned task ID. If the render takes time, ask Claude Code to check the original task.
3. Listen to the result against the video. Verify timing, levels and the rights needed for the intended edit before adding audio to the timeline.

The Ace Data Cloud team maintains Producer MCP. [Setup and tool reference](https://docs.acedata.cloud/en/mcp/producer)
