<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0b0b,50:1c1c1c,100:3a1111&height=280&section=header&text=SYNCTALKIES&fontSize=84&fontColor=ffffff&fontAlignY=40&desc=Watch%20in%20the%20shadows.%20Together.&descAlignY=60&descSize=22&descColor=b5b5b5&animation=fadeIn" width="100%" alt="SyncTalkies header" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=500&size=20&duration=3200&pause=1100&color=B5B5B5&center=true&vCenter=true&width=820&lines=A+shared+cinema+experience.+Without+the+distance.;Synchronized+playback+across+every+screen.;Live+voice%2C+video+and+reactions+in+one+room." alt="Typing tagline" />
</a>

<br/><br/>

<a href="https://sync-talkies.vercel.app">
  <img src="https://img.shields.io/badge/Launch%20SyncTalkies-FFFFFF?style=for-the-badge&logoColor=black" alt="Launch SyncTalkies" />
</a>
&nbsp;&nbsp;
<a href="https://github.com/GauravG2512/SyncTalkies-Showcase/releases/latest/download/SyncTalkies-v1.0.0.apk">
  <img src="https://img.shields.io/badge/Download%20Android%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Download Android APK" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Next.js-15-111111?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/React-19-111111?style=flat-square&logo=react&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-Ready-111111?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-Realtime-111111?style=flat-square&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/WebRTC-Mesh-111111?style=flat-square&logo=webrtc&logoColor=white" />

<br/><br/>

<img src="public/images/hero_landing.jpg" width="100%" alt="SyncTalkies cinematic landing page" />

<br/><br/>

<a href="#the-experience"><b>Experience</b></a>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="#the-watch-party"><b>Watch Party</b></a>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="#android-app"><b>Android App</b></a>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="#system-architecture"><b>Architecture</b></a>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="#technology"><b>Technology</b></a>

</div>

<img src="https://raw.githubusercontent.com/Mayur-Pagote/README_Design_Kit/main/public/Assets/Star%20Light%20Line.gif" width="100%" />

<br/>

<h2 align="center">The Experience</h2>

<p align="center"><i>Cinema is better when it is shared.</i></p>

<p align="center">
SyncTalkies turns the solitary streaming session into a connected cinema environment.<br/>
Discover films and series, watch alone, or open a private room and let every play, pause,<br/>
and punchline land at the same moment for everyone.
</p>

<br/>

<div align="center">
<img src="public/images/explore_catalogue.jpg" width="100%" alt="Explore the SyncTalkies catalogue" />
</div>

<br/>

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Discover</h3>
      Browse a TMDB and OMDb-powered catalogue of films and series, with clear classification for upcoming and currently available titles.
    </td>
    <td width="33%" valign="top">
      <h3>Stream</h3>
      Play in a dedicated high-definition Vidy player with responsive controls and precision scrubbing.
    </td>
    <td width="33%" valign="top">
      <h3>Continue</h3>
      Pick up exactly where you stopped with playback history, personal bookmarks and cloud-persisted watchlists.
    </td>
  </tr>
</table>

<br/>

<img src="https://raw.githubusercontent.com/Mayur-Pagote/README_Design_Kit/main/public/Assets/Star%20Light%20Line.gif" width="100%" />

<br/>

<h2 align="center">The Watch Party</h2>

<p align="center"><i>One screen. Everyone together.</i></p>

<div align="center">
<img src="public/images/watchparty_room.jpg" width="100%" alt="SyncTalkies synchronized watch party" />
</div>

<br/>

<p align="center">
A synchronized theatre where streaming and conversation live side by side.
</p>

<details open>
<summary><h3>Participant Gallery</h3></summary>

<p><i>A persistent, meeting-style presence for everyone in the room.</i></p>

| Capability            | What it feels like                                                                     |
| :-------------------- | :------------------------------------------------------------------------------------- |
| **Live presence**     | Webcam feeds and avatars, with smooth transitions between profile initials and camera. |
| **Active speaker**    | The current speaker is detected in real time and brought into focus.                   |
| **Voice**             | Independent, continuous audio that never interrupts the film.                          |
| **Mirrored previews** | Your own camera preview is mirrored for natural self-view.                             |
| **Presence**          | Participants remain visibly present for the full session.                              |

</details>

<details open>
<summary><h3>Lockstep Playback Engine</h3></summary>

<p><i>A versioned, server-authoritative synchronization architecture.</i></p>

| Principle                  | How it works                                                                          |
| :------------------------- | :------------------------------------------------------------------------------------ |
| **Single source of truth** | Playback state is managed centrally, so no two screens can disagree for long.         |
| **Ordered events**         | A monotonic `stateVersion` guarantees every event is applied in the correct sequence. |
| **Time-accurate**          | Elapsed playback is derived from timestamps, not estimated from delays.               |
| **Live transport**         | Synchronization flows through Supabase Broadcast in real time.                        |
| **Self-correcting**        | Drift is detected and corrected continuously while the film plays.                    |
| **One-click rejoin**       | GO LIVE brings any viewer back to the room's current moment instantly.                |

<br/>

**Supported media sources**

| Source               | Integration                           |
| :------------------- | :------------------------------------ |
| Vidy                 | Native streaming integration          |
| YouTube              | Embedded player                       |
| Twitch               | Embedded player                       |
| MP4 / WebM           | Native browser playback               |
| HLS                  | Browser-compatible adaptive streaming |
| Third-party websites | Embedded browser and tab sharing      |

</details>

<details open>
<summary><h3>Host Command Center</h3></summary>

<p><i>Complete control over the room, from the first guest to the last.</i></p>

| Control             | Detail                                                                   |
| :------------------ | :----------------------------------------------------------------------- |
| **Capacity**        | Set the room size anywhere from 2 to 100 participants.                   |
| **Admission**       | Lock the room at any moment to stop new arrivals.                        |
| **Invitations**     | Secure, expiring SHA-256 invitation tokens, cryptographically generated. |
| **Moderation**      | Remove or ban participants with a single action.                         |
| **Leadership**      | Transfer host privileges to another participant.                         |
| **Playback rights** | Decide centrally who is allowed to control playback.                     |

</details>

<details open>
<summary><h3>Real-Time Interaction</h3></summary>

<p><i>A shared layer of conversation that moves with the film.</i></p>

| Feature           | Detail                                                              |
| :---------------- | :------------------------------------------------------------------ |
| **Room chat**     | Live messaging with persistent message history.                     |
| **Reactions**     | Floating reactions drift across the theatre interface.              |
| **Arrivals**      | Join and leave notifications keep the room aware of who is present. |
| **Presence sync** | Real-time presence is kept accurate across every participant.       |
| **Voice**         | Continuous voice communication alongside the picture.               |

</details>

<br/>

<img src="https://raw.githubusercontent.com/Mayur-Pagote/README_Design_Kit/main/public/Assets/Star%20Light%20Line.gif" width="100%" />

<br/>

<h2 align="center" id="android-app">SyncTalkies for Android</h2>

<p align="center"><i>Your private cinema, now in your pocket.</i></p>

<p align="center">
Stream solo, browse trending films and series, or jump straight into a synchronized watch party<br/>
from your Android device with the native SyncTalkies app.
</p>

<br/>

<div align="center">

| Solo Home & Trending | Discover & Filter |
| :---: | :---: |
| <img src="public/images/android_solo.jpg" width="260" alt="SyncTalkies Android Solo screen" /> | <img src="public/images/android_discover.jpg" width="260" alt="SyncTalkies Android Discover screen" /> |

<br/>

<a href="https://github.com/GauravG2512/SyncTalkies-Showcase/releases/latest/download/SyncTalkies-v1.0.0.apk">
  <img src="https://img.shields.io/badge/Download%20SyncTalkies%20v1.0.0%20(.apk)-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Download SyncTalkies v1.0.0 APK" />
</a>

<br/><br/>

<sub>Direct download from <a href="https://github.com/GauravG2512/SyncTalkies-Showcase/releases/tag/v1.0.0">Release v1.0.0</a> (<code>SyncTalkies-v1.0.0.apk</code>). Enable <i>Install unknown apps</i> on Android if prompted.</sub>

</div>

<br/>

<img src="https://raw.githubusercontent.com/Mayur-Pagote/README_Design_Kit/main/public/Assets/Star%20Light%20Line.gif" width="100%" />

<br/>

<h2 align="center" id="system-architecture">System Architecture</h2>

<p align="center"><i>How a single play button reaches every screen in the room.</i></p>

<details open>
<summary><h3>High-Level Architecture</h3></summary>

```mermaid
flowchart TB
    U["SyncTalkies Users"] --> F["Next.js 15 / React 19"]

    F --> A["Application Layer"]
    A --> AUTH["Supabase Authentication"]
    A --> DB[("PostgreSQL Database")]
    A --> RT["Supabase Realtime"]

    RT --> P1["Participant 1"]
    RT --> P2["Participant 2"]
    RT --> P3["Participant N"]

    P1 <-->|"WebRTC"| P2
    P2 <-->|"WebRTC"| P3
    P1 <-->|"WebRTC"| P3

    F --> MEDIA["Media Integration Layer"]
    MEDIA --> TMDB["TMDB API"]
    MEDIA --> OMDB["OMDb API"]
    MEDIA --> PLAYER["Video Players"]

    style U fill:#151515,stroke:#777,color:#fff
    style F fill:#202020,stroke:#aaa,color:#fff
    style A fill:#252525,stroke:#aaa,color:#fff
    style DB fill:#151515,stroke:#777,color:#fff
    style RT fill:#301010,stroke:#b33,color:#fff
    style P1 fill:#151515,stroke:#777,color:#fff
    style P2 fill:#151515,stroke:#777,color:#fff
    style P3 fill:#151515,stroke:#777,color:#fff
    style MEDIA fill:#202020,stroke:#aaa,color:#fff
    style TMDB fill:#151515,stroke:#777,color:#fff
    style OMDB fill:#151515,stroke:#777,color:#fff
    style PLAYER fill:#151515,stroke:#777,color:#fff
```

</details>

<details>
<summary><h3>Playback Synchronization Flow</h3></summary>

```mermaid
sequenceDiagram
    autonumber
    participant H as Host
    participant R as Supabase Realtime
    participant D as PostgreSQL
    participant P as Participants

    H->>H: Play / Pause / Seek
    H->>R: Broadcast playback event
    H->>D: Persist playback state
    R-->>P: Distribute versioned event
    P->>P: Validate stateVersion
    P->>P: Calculate target playback time
    P->>P: Apply synchronization
    P-->>R: Report playback status
```

</details>

<details>
<summary><h3>WebRTC Communication</h3></summary>

```mermaid
flowchart TD
    H["Room Host"] --> S["Signaling via Supabase"]
    G1["Guest 1"] --> S
    G2["Guest 2"] --> S
    G3["Guest 3"] --> S

    S --> ICE["ICE Candidate Exchange"]

    ICE --> P2P["WebRTC Peer Connections"]

    P2P <--> V["Voice Communication"]
    P2P <--> C["Camera Streams"]

    ICE --> STUN["STUN Server"]
    ICE --> TURN["TURN Relay Fallback"]

    style S fill:#301010,stroke:#b33,color:#fff
    style P2P fill:#202020,stroke:#aaa,color:#fff
    style V fill:#151515,stroke:#777,color:#fff
    style C fill:#151515,stroke:#777,color:#fff
    style ICE fill:#202020,stroke:#aaa,color:#fff
    style STUN fill:#151515,stroke:#777,color:#fff
    style TURN fill:#151515,stroke:#777,color:#fff
```

</details>

<br/>

<img src="https://raw.githubusercontent.com/Mayur-Pagote/README_Design_Kit/main/public/Assets/Star%20Light%20Line.gif" width="100%" />

<br/>

<h2 align="center">Technology</h2>

<div align="center">

|       Layer       |                                                                                                                                        Stack                                                                                                                                        |
| :---------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|  **Application**  |                                                                           <img src="https://img.shields.io/badge/Next.js%2015%20App%20Router-111111?style=flat-square&logo=nextdotjs&logoColor=white" />                                                                            |
|   **Interface**   |                              <img src="https://img.shields.io/badge/React%2019-111111?style=flat-square&logo=react&logoColor=white" /> <img src="https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=white" />                               |
|    **Styling**    |                                     <img src="https://img.shields.io/badge/Tailwind%20CSS%20v4-111111?style=flat-square&logo=tailwindcss&logoColor=white" /> <img src="https://img.shields.io/badge/Lucide%20Icons-111111?style=flat-square" />                                     |
| **Data and Auth** |                   <img src="https://img.shields.io/badge/Supabase%20PostgreSQL%2015-111111?style=flat-square&logo=supabase&logoColor=white" /> <img src="https://img.shields.io/badge/Supabase%20Auth-111111?style=flat-square&logo=supabase&logoColor=white" />                    |
|   **Realtime**    |                   <img src="https://img.shields.io/badge/Supabase%20Realtime%20Broadcast-111111?style=flat-square&logo=supabase&logoColor=white" /> <img src="https://img.shields.io/badge/WebRTC%20Mesh-111111?style=flat-square&logo=webrtc&logoColor=white" />                   |
|    **Network**    |                                                       <img src="https://img.shields.io/badge/Google%20STUN-111111?style=flat-square" /> <img src="https://img.shields.io/badge/OpenRelay%20TURN-111111?style=flat-square" />                                                        |
|   **Metadata**    |                                                            <img src="https://img.shields.io/badge/TMDB%20API-111111?style=flat-square" /> <img src="https://img.shields.io/badge/OMDb%20API-111111?style=flat-square" />                                                            |
|   **Security**    | <img src="https://img.shields.io/badge/SHA--256-111111?style=flat-square" /> <img src="https://img.shields.io/badge/Zod-111111?style=flat-square&logo=zod&logoColor=white" /> <img src="https://img.shields.io/badge/Sliding--Window%20Rate%20Limiting-111111?style=flat-square" /> |
|    **Testing**    |                                                                                  <img src="https://img.shields.io/badge/Vitest-61%20Tests-111111?style=flat-square&logo=vitest&logoColor=white" />                                                                                  |

</div>

<br/>

<details open>
<summary><h3>Engineering Highlights</h3></summary>

<br/>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Event-driven synchronization</h4>
      Every playback action is an ordered, versioned event, so late arrivals converge on the correct state.
    </td>
    <td width="50%" valign="top">
      <h4>Peer-to-peer media</h4>
      Voice and camera streams travel directly between participants through WebRTC, with TURN relay as a fallback.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Persistent cloud data</h4>
      Histories, bookmarks and watchlists are stored in the cloud and follow the user across devices.
    </td>
    <td width="50%" valign="top">
      <h4>Secure by default</h4>
      Row Level Security protects every database operation, and room invitations are cryptographically generated.
    </td>
  </tr>
</table>

</details>

<br/>

<img src="https://raw.githubusercontent.com/Mayur-Pagote/README_Design_Kit/main/public/Assets/Star%20Light%20Line.gif" width="100%" />

<br/>

<div align="center">

<h2>Built for the Love of Cinema</h2>

<p><i>Your people. Your movies. Your cinema.</i></p>

<img src="public/images/hero_landing.jpg" width="100%" alt="SyncTalkies cinematic landing page" />

<br/><br/>

<a href="https://sync-talkies.vercel.app">
  <img src="https://img.shields.io/badge/Enter%20the%20Cinema-FFFFFF?style=for-the-badge&logoColor=black" alt="Enter the Cinema" />
</a>
&nbsp;&nbsp;
<a href="https://github.com/GauravG2512/SyncTalkies-Showcase/releases/latest/download/SyncTalkies-v1.0.0.apk">
  <img src="https://img.shields.io/badge/Download%20Android%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Download Android APK" />
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3a1111,50:1c1c1c,100:0b0b0b&height=120&section=footer" width="100%" alt="Footer" />

<sub>Engineered with precision for modern cinephiles.</sub>

<br/><br/>

<img src="https://raw.githubusercontent.com/Mayur-Pagote/README_Design_Kit/main/public/Assets/Pixel%20Cat.gif" width="100" alt="Pixel Cat" />

<br/>

<sub>© SyncTalkies. All rights reserved.</sub>

</div>
