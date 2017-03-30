## **Summary of Spring 2016 Dev Meeting Survey**
n=20

### Do you have prior experience with a project management tool that could help guide the decision-making process?

_Trello_  
Poor fit for managing development but might be okay if used exclusively for non-development work
Gave little value over GitHub
Kanban boards (in both Trello and Waffle) are useful for grouping tasks based on need, difficulty, etc.

_Waffle_  
waffle.io is the least worst of these choices since the "source of truth" is GitHub

_JIRA_  
Difficult to integrate with GitHub Issues
in certain aspects it can be better than Github Issues
did not work well as a bug tracker on a single repo
Seems heavyweight, prefer GitHub
complex and painful to work with
integration with Github is awful and artificial
not bad but lacks native Github integration in the free account and is probably incomplete as a project management tool: no burndowns, epics, or story point support
A pain for those used to GitHub but it seems to work for larger research labs

_Zenhub (built on top of GitHub)_  
offers a high level layer for project management. It has some common tools such as epic (recent addition), kanban dashboards, size estimation, burndown charts, todo lists, etc. It still lacks some pieces but it is growing well enough to be functional by now and will be better in the future.

_Smartsheets_  
Mostly to read sheets made by others
Seemed powerful

### General comments on  tools: 
* Overly complex tools fall out of use quickly. Often the tools emphasize one goal (management tracking or lines of code produced) at the expenses of others (strategy, refactoring code, sustaining work, customer satisfaction)
* Several respondents reported using Trello or Waffle for a short period of time 
* Two respondents reported having no experience with PjM tools 
* “We run everything on Slack. I use glip for other side team projects and the task manager works well.”

### Other responses: 
Issues are a poor way to design the work to be done on reasonably complex software. In my previous role there was value in adopting a model-based approach for managing not only the system of interest (which we lack, for the most part) but also the demand from downstream users, constraints and exploration/what ifs. Unfortunately, these tools are not yet "web scale.” Managing a consistent model across XX users across X platforms is not really feasible. However, a more limited number of users probably could make something like modelio, papyrus or other CASE/CASyE tools work. One exception would be some of the simpler models, like QFD and prioritization matrices. These can be built in google forms, and provide at least a perspective, even if it is wrong, that encapsulates risk, user preference, technologist assessment and task interrelationships. Tying these to the actual work issues is another story. A big setup like Rational or MagicDraw might have a plugin for Jira, etc. Another way to think about it is as a data interchange format: http://open-services.net/



### What existing challenges do you hope will be solved by adopting a project management tool or project management approach in general?

* Communication and organization: helping teams organize themselves better and know who else may be working on something they need, when that might be ready, etc.
* Prioritization: helping everyone know what needs to be done first, and what else can be impacted by specific activities.
* Resource allocation: identifying bottlenecks early and directing resources to them.
* Community understanding of project direction: I hope once our roadmap and plans are more clearly outlined, we'll be able to communicate this in a clear way that helps the broader community.
* Tracking of impact: as we achieve specific milestones, I hope we'll be able to then track and record more easily how they are received and what impact they have. This will be useful both for our own internal process and for reporting to funders.
* Better understanding of leadership priorities; better planning view for the next 2-3 weeks; who are the decision makers on a project
* Having a higher level overview of what work is in progress on the project.
* I hope the project management tool we choose provides clarity into the high level basics regarding how we prioritize and schedule both technical and operations work at Project Jupyter. I hope that it allows us to collaborate and communicate better about our strategic initiatives and puts a timeline and outline in place for how we will achieve our larger goals.
* Centralize and prioritize tasks
* I would hope that using a project management tool will allow different aspects of the project to have a better sense of what the long-term goals are for all the other parts of the project, and a better sense of what is being tackled currently. I hope that this will also be visible to people outside the core development team (i.e. nights-and-weekends contributors, and new contributors)
* Losing track of discussions that need attention (bug reports, proposals, etc.)
* Probably a better specification around teams will make us more focused and productive.
* It is a little bit hard to me to figure out how the project management techniques will work in a open source and partial-time contributors environment, but really eager to know how this evolve…
* Focus and accountability
* Accountability
* Better overall signaling and communication across the wider group.
* Transparency would be the biggest win. Looking back, had we done a facilitated problem-solving session around "How might we bring more IDE-like features to the Notebook?", we would have gotten to, and have record of, the reasons for selecting Phosphor over, say, React. Or maybe we would have chosen React. Or GWT. Who knows?
* Communication
* Clearer goals and roadmaps across the whole ecosystem.
* Managing roadmaps and issues



### Based on the outcomes of the Spring 2016 Dev Meeting, what would you like to see the project accomplish in the next 3, 6, and 12 months?

|3 months | 6 months | 12 months |
|---------|----------|-----------|
|Clear roadmap and team outline, with teams making concrete progress on this roadmap with periodic check-ins and knowledge of how other teams are moving forward.|Iron out the kinks of the above process so that team dynamic is vastly improved, successful delivery on most roadmap items, as well as a clear and actionable diagnostic on why some weren't met. |Total world domination (at least in education) |
|Radically improve team communication and sharing of information; more positive, encouraging, and appreciative working environment.| Move toward a better balance in project and beyond development | Second release of JupyterLab |
|Better communications and collaboration across the team of key developers | Higher engagement / connectivity with the wider Jupyter community of users |Widget persistence in sidecar file |
Improved Operations: define our mission and strategic objectives | Implementation of systems and processes that make the work that we collectively do feel cohesive and organized | Release notebook with Real-time collaboration /RTC implemented |
Publish a product roadmap that includes a timeline |

Improved processes: events, website, social media, marketing analytics |

Release IPython 5 |

Release JupyterHub with services |

Prototype sharing in JupyterHub |

Reference implementations, tutorial materials for JupyterHub deployments |

JupyterLab alpha released |

Start to work on a focused-teams-based approach, learn to work with a project management tools selected. |

Better enable members of our community to help each other |

JupyterLab MVP |
 
IPywidgets 6.0 |

UX improvements |

I am excited to see the docs work pushing forward and making things clearer and more accessible to users and part-time contributors. |





Release notebook 5 with JupyterLab |

More complete implementation of sharing in JupyterHub |

KernelNanny implementation |

Prototype real time collaboration |

Keep working on the teams consolidation, giving them enough space to push forward their niche but also requesting good communication between them |

Address the big asks from the UX survey; git integration, improved version control of notebook documents, integration with native editors |

JupyterLab adoption and third party plugins, user feedback |

Clear timeline for things like JupyterLab and the redesign of the notebook front end. I hope that these major refactorings/rewritings will finish soon. It feels a bit like it's not really worth it to contribute to things in the existing notebook front end since it is going to be eventually replaced, but that's a bad state to be in because it means bugs are less likely to be fixed and UX is less likely to be improved. |








Real-time collaboration implemented |

JupyterLab in wide deployment |

JupyterLab replaces the existing notebook |

Clear established teams working coordinately toward several of the aims we have as a project. |

Improve code completion and debugging |

Better communication between different parts of the project, and a stronger emphasis on recruiting new contributors (especially part-time contributors). |


### General feedback / not time-bound
More realistic meeting of new roadmap deliverables (that would be created in 6 months) thanks to a smoother process, with good communication between teams and tracking of resources. 
Continually updated roadmap of major features being worked on and the priority of each.
Well-defined project scope articulated to the broader community (what is Project Jupyter, and what is it not).
High visibility of team operations via automated or semi-automated metrics on github and other channels.
Better task prioritization, community onboarding, and cross team collaboration.
More efficient all-hands dev meeting with better ability to plan outcomes and deliverables for next cycle, and the opportunity to start concrete technical work at dev meeting.
Publish the Jupyter overview paper. 
Kernel nanny process 
Transparent one-time passwords by default on the notebook server
Build a web console
Internationalisation of the interface (& docs?) 
Conversion of notebooks with citations.
Exploration of alternative front-end designs based on Polymer, React, Backbone, and Angular.
JupyterLab
Make JupyterLab a competitor to R-Studio and Tableau
Release Jupyterlab and gain community additions in the form of plugins.
I'm looking forward to JupyterLab's release.
Work more with downstream (linux distros, anaconda, homebrew, docker, etc) to make it easier to use jupyter in "The Way" that a user is expecting
Multi-user collaboration
Create a seamless user experience!
Better DX (developer experience) to increase the number of contributors
Stretch goal: world domination


