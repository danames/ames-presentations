---
marp: true
theme: ames
size: 16:9
paginate: false
title: "Ask-HydroShare: An Open-Source, Provenance-Grounded RAG Interface for Natural-Language Discovery across CUAHSI HydroShare"
description: "AGU Annual Meeting · San Francisco, California · December 10, 2026"
---

![bg contain](images/slide-01.jpg)

<!--
Ask-HydroShare lets people ask questions of the CUAHSI HydroShare repository in plain language. The talk describes how access was opened at three levels (resource metadata, science metadata, and data content), as a chat page for people and as an open endpoint that any AI assistant can use.
-->

---

![bg contain](images/slide-02.jpg)

<!--
A question about a repository can reach three depths. Level 1 needs only the resource metadata: what streamflow data is there for Utah? Level 2 needs the science metadata kept with each file: which datasets measured dissolved oxygen, and in what units? Level 3 needs the values inside the data files: what was the minimum Great Salt Lake level in 2022? The right-hand column is the recipe the next three slides follow: RAG the resource metadata, index the science metadata, profile the raw data.
-->

---

![bg contain](images/slide-03.jpg)

<!--
Level 1. Every HydroShare resource carries a title, abstract, authors, keywords, and spatial and temporal coverage. That metadata was harvested for 8,801 public resources (snapshot of July 29, 2026) and built into a retrieval index, one record per resource, matched by meaning as well as by exact words. The same metadata is on the open web, where search engines index each resource page. The lower panels compare HydroShare's own Discover search with Ask-HydroShare for the same query, "streamflow data in Utah": Discover ranks resources that contain the words, and the retrieval index matches the concept and answers with a link to each resource. The same index is open to AI assistants through ten MCP tools that can also count, rank and list.
-->

---

![bg contain](images/slide-04.jpg)

<!--
Level 2. Science metadata describes what is inside each file: for a time series, the variable, unit, site and time range; for a NetCDF grid, its variables and dimensions; for a raster, its bands and cell size. HydroShare stores this only for files it recognises as one of its content types (typed files). 3,035 of the 8,801 public resources hold typed files, which sets the ceiling for this level; 2,995 were still public and have been read and indexed, about 12,200 files and 17,625 variables. The example shows why the abstract is not enough: of 38 Logan River Observatory site records, 6 mention oxygen in their resource metadata and the other 32 say the variables are listed in the files. A question about a variable becomes one tool call against the indexed variables, and the answer returns each dataset, its file, the variable and the unit.
-->

---

![bg contain](images/slide-05.jpg)

<!--
Level 3. For each CSV table and time-series file (up to 25 MB), every numeric column is parsed once and a profile is stored: count, minimum and maximum with their dates, mean and median, by year and by month. 34,505 columns in 506 resources had been profiled as of November 19, 2026. The example is the south arm file from the Great Salt Lake Level and Volume Time Series resource: for calendar year 2022 the stored profile gives a minimum of 4,188.5 ft on November 7. A question about a number becomes one tool call that reads the stored profile, not the file, and returns the value, its date, the count and the file it came from. Profiles describe the data as deposited; nothing is corrected, filled or converted.
-->

---

![bg contain](images/slide-06.jpg)

<!--
One question routed through all three levels: what was the minimum Great Salt Lake level in 2022? No route is hard-wired. The LLM model is given the question and the published list of tools (each tool's name, purpose and arguments), calls one, reads the result, and chooses the next. At Level 1 it searches the resource metadata and gets back a resource and its identifier. At Level 2 it lists the files and finds the right file and column. At Level 3 it requests the 2022 profile of that column. The answer is 4,188.5 ft on November 7, 2022 (south arm), with the file and a link to the resource. This was a live run on December 3, 2026; the steps shown are condensed.
-->

---

![bg contain](images/slide-07.jpg)

<!--
The same LLM model (Google Gemini 3.8 Flash) answering one question at each level, alone and then with the Ask-HydroShare tools. Level 1: alone it declines to give the fraction of resources with a DOI; with the tools it counts 1,903 of 8,801 (21.6%). Level 2: alone it describes the Logan River monitoring program from memory without links; with the tools it returns six datasets, each with its file and units. Level 3: alone it answers about 4,190.2 ft, which is 1.7 ft too high and has no source; with the tools it returns 4,188.5 ft on November 7, 2022, citing the file. These are single runs from December 3, 2026, shown as examples, not a benchmark; the footnote notes where the service's fallback model answered.
-->

---

![bg contain](images/slide-08.jpg)

<!--
A measurement on Level 1 type questions. Sixty labelled questions were asked three ways: an LLM model with web search, the retrieval (RAG) chat, and the same LLM model calling Ask-HydroShare's ten MCP tools. The chart shows precision of the top ten results (a lower bound) by kind of question; the MCP tools win or tie in every group. For nine questions about the whole collection, such as what share of resources carry a DOI, the tools answered 8 of 9 correctly, the LLM model with web search 0 of 9, and the RAG chat cannot be asked such questions. A similar test for Levels 2 and 3 is under way.
-->

---

![bg contain](images/slide-09.jpg)

<!--
Why MCP. The graphic compares two ways to get power to a phone: hardwiring it into the wall, or using a standard outlet. Without a standard, every AI project hand-wires its own way into each dataset. With the Model Context Protocol (MCP), a repository publishes one set of tools and any AI assistant can plug in. For HydroShare, the ten Level 1 tools are that outlet, and they are open today. The ten tools are describe_corpus, search_resources, get_resource, list_by_author, count_by, rank_values_by, rank_resources_by, coverage_report, spatial_query and related_resources.
-->

---

![bg contain](images/slide-10.jpg)

<!--
Coverage thins with depth. Level 1 reaches all 8,801 public resources in the July 2026 snapshot. Level 2 reaches 2,995 (34%), the resources whose files HydroShare has typed and that are still public. Level 3 reaches 506 (6%), the resources with tables that could be parsed. Next steps: finish the three-level benchmark, keep the snapshot current as HydroShare grows, reach files that carry no typed metadata, and add permission-aware access to private resources. Ask-HydroShare is live in two forms: a chat page for people and an MCP endpoint for AI assistants.
-->

---

![bg contain](images/slide-11.jpg)

<!--
Beyond the chatbot. Working today: Level 1 is open at the MCP endpoint as ten tools any AI client can add; Levels 2 and 3 run behind the site's agent, built the same way; USGS observations are available through tools of the same design. Proposed next steps: open Levels 2 and 3 on the MCP endpoint, apply the same pattern to more sources, and build a registry that runs each server's probe question. Later: assistants hosted by the repositories themselves, and public-facing sites only after an evaluation with a safety case. On the left, each MCP server declares its coverage: extent, exclusions, denominators, freshness, what an empty answer means, and one question it must always answer. This is a specification with worked examples today, not a running registry. The photos are Lake Powell, Bear Lake and Utah Lake, from the HydroMap Data Watch.
-->

---

![bg contain](images/slide-12.jpg)

<!--
The vision: Ask-Water. The screen captures show a working prototype at ask-hydroshare.hydromap.com/water, taken December 4, 2026. On the left is its registry of water data servers: the Ask-HydroShare catalogue tools, the CIROH National Water Model server, and USGS Water Data observations. On the right is one live answer to a question about the Logan River: observed USGS flow at the gage, and HydroShare datasets on its water quality, each labelled by its source. HydroShare and USGS answer together today; the National Water Model server is registered and waits for its endpoint. The proposed next step is to admit more sources by the same rules, so that one chat reaches every water data source that registers and says what it can and cannot see.
-->

---

![bg contain](images/slide-13.jpg)

<!--
Thank you. The QR code opens the chat page at ask-hydroshare.hydromap.com. The MCP endpoint for AI assistants is ask-hydroshare.hydromap.com/mcp/; opening that address in a browser shows instructions for adding it as a connector.
-->
