---
title: Arista Pacific Northwest Region Newsletter
description: Stay up to date with the latest Arista EOS releases, security advisories, and field notices from Arista. 
---



![Image Placement](img/Arista_Logo_copy.png)

# Arista Pacific Northwest Region Newsletter

Welcome to the Fall 2026 Newsletter for Arista customers in the U.S. Pacific Northwest Region! 

We welcome your feedback on the newsletter. If you have any ideas or suggestions on how to improve the newsletter, please reach out to [pnw@arista.com](mailto:pnw@arista.com){: target="_blank" }.  

---

## Leadership Perspectives — Recent Blogs from Arista Leadership

<div class="grid cards" markdown>

-   **Real-Time AI Inferencing Demands a Distributed Front-End Network**
    ---
    *Nov 17th, 2026: Tyson Lamoreaux and Brendan Gibbs describe a distributed front-end network approach for distributed inferencing. This post explores how Arista’s unified EOS architecture and expanded R4 routing portfolio deliver the secure, low-latency front-end network required to power it.*
    
    [Read Blog](https://blogs.arista.com/blog/real-time-ai-inferencing){: target="_blank" }

-   **Next-Gen Scale-Up Networking for AI Fabrics**
    ---
    *Oct 7th, 2026: Arihant Jain and Vijay Vusirikala detail Arista's open, Ethernet-based "Scale-Up" architecture that leverages the ESUN initiative and advanced liquid-cooled rack designs to link hundreds of AI accelerators into a single supercomputing instance without vendor lock-in.*
    
    [Read Blog](https://blogs.arista.com/blog/next-gen-scale-up-networking-for-ai-fabrics){: target="_blank" }

</div>

[Explore All Blogs](https://blogs.arista.com/blog){: target="_blank" }

---

## Pacific Northwest Region Tech Tip of the Quarter

!!! info "Time Travel is Real: Troubleshooting with CloudVision's Topology Replay"
    <div style="font-size: 1.15em; line-height: 1.5;" markdown>
    Ever tried to troubleshoot a transient network issue that happened at 3:00 AM, long after the alerts have cleared and the logs have rolled over? 
    
    Enter **CloudVision's Topology Replay**—essentially a DVR for your entire network state.
    
    **Why it matters:** Because Arista EOS streams *every* state change to CloudVision's Network Data Lake (NetDL), you aren't limited to relying on syslog messages or real-time polling. You can seamlessly scrub backward in time to see the exact state of your topology, routing tables, MAC addresses, and interface counters at the precise millisecond an issue occurred. No more guessing what the network looked like during a blip.
    
    **Pro Tip:** The next time you are investigating a past event, navigate to the **Topology** view in CloudVision. Look for the **Time / Clock icon** at the bottom of the screen. Click it, switch from *Live* to *Historical*, and punch in the exact date and time of the incident. Watch your entire topology map, link health colors, and device states instantly revert to exactly how they looked at that very moment!
    </div>

---
## Featured Articles

###  How to Discover and Remediate CVEs with No Impact to the Network Using CloudVision
By: Alex Bojko, Advisory Systems Engineer
<br>

As network infrastructures scale and cyber threats evolve at ever increasing speeds, maintaining a hardened security posture is no longer a feasible manual exercise. 

When a new Common Vulnerabilities and Exposures (CVE) or PSIRT (Product Security Incident Response Team) advisory is announced, network operations teams are immediately on the clock to identify impacted devices, assess the risk, and deploy remediation changes.

Due to project Glasswing and Mythos, and other advancements in AI driven vulnerability discovery, the amount of new CVEs impacting network infrastructure has risen dramatically. This is putting an enhanced focus and additional stress on network operations teams to maintain network security compliance. In short, we need a method that will assist us in identifying which CVEs are impacting our devices and a seamless approach to remediating them.

<br>
Arista provides not one, but two powerful, automated workflows to streamline this exact process.

- the turnkey UI-driven approach of CloudVision
- and the programmatic, CLI-driven approach using the ANTA PSIRT (Arista Network Test Automation) Feature

In this article, we will discuss and outline the first approach, starting with CloudVision as a Service (CVaaS). Stay tuned next month for Part 2, which will include a detailed write up on the ANTA PSIRT approach.

<br>
**Part 1: Discovering and Remediating CVEs using CloudVision**

Let's start with an example scenario. It's a random Tuesday afternoon and you've just left your fourth meeting for the day. Your boss is growing concerned with the advancements of AI and how that will impact network security, and messages you asking you to detail exactly how you plan to keep the network hardened. Luckily for you, CloudVision is at your disposal. 

After doing some research, you learn that Arista (among all other vendors) is seeing an increase in CVEs impacting network devices due to advancements in AI based vulnerability detection methods. The first question we must answer is as follows:

<br>
> *"How do I know when one of my EOS devices becomes impacted by a new CVE?"*

<br>

Since we have access to CloudVision, and have successfully onboarded all of our EOS devices, we can leverage the powerful "Event Notification" feature to answer this question. 

Events are generated when criteria for a specific issue is met, and are visible in a dedicated "Events" tab within CloudVision. 
<br>

<figure markdown="span">
  ![First Pic](img/Oct-26-1.png)
  <figcaption>CloudVision Events Page</figcaption>
</figure> 
We have the ability to configure alerting to 3rd party receivers when a new event impacts one or all of our devices (see screenshot below for list of 3rd party integrations). For this case, we will need to configure event notifications for "CVE Exposure." 

<figure markdown="span">
  ![First Pic](img/Oct-26-2.png)
  <figcaption>CloudVision Event Notification 3rd Party Integrations</figcaption>
</figure> 

<br>

Detailed steps for configuring event notifications in CloudVision can be found at the following link: [CloudVision Event Notifications](https://www.arista.io/help/articles/events-configure-notifications){: target="_blank" }.

Once configured, anytime a new CVE is found to be impacting one of our Arista switches, we will receive an alert within the 3rd party source that we provisioned for alerts. Below is an example from Google Chat:

<figure markdown="span">
  ![First Pic](img/Oct-26-3.png)
  <figcaption>CloudVision Event Notification Alert - Google Chat</figcaption>
</figure> 

Knowing exactly when a new CVE is detected on a device is very powerful, but that leads us to the next question:

<br>
> *"Where can I go to see a list of all the CVEs currently impacting all of my EOS devices?"*

<br>

Under the Device tab, CloudVision has a built in "Compliance Dashboard" that details CVE's, Bugs, Configuration and Image Compliance, and End of Sale and Software Support information. 

It is here, within the CVE and Bug section, where we can find a list detailing:

- CVE ID
- Severity Level
- Description
- Number of Impacted EOS devices
- Hostname of each impacted device
- EOS Version introduced
- EOS Version Fixed


<figure markdown="span">
  ![First Pic](img/Oct-26-4.png)
  <figcaption>CloudVision Compliance Overview Dashboard</figcaption>
</figure> 

<br>

The Compliance Overview Dashboard provides you with a one stop shop to see everything you need to know about CVEs that are impacting EOS devices on your network. It even lists the version of EOS in which the CVE was fixed!

For more information on the compliance dashboard, see the following link: [CloudVision Compliance Dashboard](https://www.arista.io/help/articles/devices-compliance-bug-cve){: target="_blank" }. 

Armed with this information, we can move on and ask this question:

<br>
> *"I know which version of EOS I need to upgrade to in order to remediate CVEs from my device. Can I use CloudVision to facilitate EOS upgrades? And how long should I expect my switch to remain offline during the software reboot? I need to notify other teams and customers of this upcoming outage window."*

<br>

Here's where things get very interesting. Not only can CloudVision be used to orchestrate EOS software upgrades, we can orchestrate them in such a way so that they are hitless (completely invisible to end hosts with no impact to the network). 

Once we have identified the target version of EOS to upgrade to in order to remediate the CVE impact, we can then leverage the Software Management Studio to orchestrate the image upgrade.  The Studio is located within the Provisioning tab of CloudVision, and allows us to download the EOS image and assign it to a single device or group of devices all without leaving CloudVision. Gone are the days of navigating to the software download portal, downloading the .swi image to a USB stick, and manually upgrading switch by switch!

For more information on the software management studio, see the following link: [CloudVision Software Management Studio](https://www.arista.io/help/articles/provisioning-studios-built-in-software){: target="_blank" }.


<figure markdown="span">
  ![First Pic](img/Oct-26-5.png)
  <figcaption>CloudVision Studios - Software Management Studio</figcaption>
</figure> 

Once assigned, we submit the workspace in Studios and navigate to the prompted Change Control tab. Before executing, we must specify this upgrade as a SSU (Smart System Upgrade) in order to upgrade in a hitless fashion. We can do this using one of two methods, using a preconfigured change control template or via the Device Arguments section.

Leveraging a hitless upgrade using a preconfigured Change Control Template is shown below. The template is the ideal approach, providing you with pre-set stages where Snapshots, or outputs of various show commands, can be integrated into the change control, as well as automatically designating the device for a hitless SSU upgrade. 


For more information on Change Control Templates, see the following link: [Change Control Templates](https://www.arista.io/help/articles/provisioning-change-control-templates){: target="_blank" }.

<figure markdown="span">
  ![First Pic](img/Oct-26-6.png)
  <figcaption>CloudVision Change Control Template</figcaption>
</figure> 

Leveraging a hitless upgrade using the Device Arguments tab is shown below. This is the required approach if not leveraging a pre configured template.

<figure markdown="span">
  ![First Pic](img/Oct-26-7.png)
  <figcaption>CloudVision Change Control - SSU Argument Option</figcaption>
</figure> 

At this point, you may be asking yourself another question:

<br>
> *"Is this upgrade truly hitless, won't I impact end users once I execute this Change Control and upgrade the software on my switch?"*

<br>

The answer to that question is as follows: This is a truly hitless upgrade, and there will not be any noticeable impact to end users. With SSU, the device still reloads, however it uses the last known state of the control plane to continue forwarding traffic in the data plane during the reload while the control plane is offline, all while still supplying PoE to end devices and full connectivity to users. 

For more information on EOS Hitless Upgrades, see the following link: [EOS Hitless Upgrades](https://tech-library.arista.com/solution_guides/ssu/){: target="_blank" }. 

Once the SSU hitless upgrade method is specified on the desired device(s) within the Change control, we can execute the change control and upgrade the device. 

That brings us to the final question:

<br>
> *"How do I verify the CVEs are no longer impacting my device(s)?"*

<br>

The answer to this question is the same approach to how we identify which CVEs are currently impacting our EOS devices. The Compliance Overview Dashboard in CloudVision will automatically update both once new CVEs are found, and once CVEs are remediated, all thanks to the real time streaming telemetry capabilities of Arista EOS and CloudVision. 

---

## __*Upcoming Events*__  
Arista hosts various events throughout the year for you! Members of our team organize these informative events to showcase Arista's ability to not only help improve your network, but to also assist by providing a set of tools to improve your operations!  

Click on the boxes below to be directed to Arista's website for additional lists of Webinars and Events.


<div class="grid cards" markdown>

-   __Webinars__  

    --- 

    We make it easy for you to view products that are of interest, all virtually! Technical members of the team showcase outstanding explanations of the products. Click below to see our list of Webinars. 

    [Arista Webinars](https://www.arista.com/en/company/news/webinars){.md-button target="_blank"}

-   __Events__ 

    ---
    Join us in person to get a closer look at our list of products and solutions, as well as get the chance to meet members of the team. Click below to see our list of upcoming Events. 

    [Upcoming Events](https://www.arista.com/en/company/news/events){ .md-button target="_blank" }


</div>

--- 


## __*Software Updates*__
![Image Placement](img/software_upgrades_condensed.png)


*Stay informed on the latest software updates across all Arista products and services.*

|  Software    | Version      |  Release Date |
| :-----------: | :-----------: | :-----------: |
| __EOS__           | 4.36.4M <br> 4.37.1F | December 16, 2026 <br> December 18, 2026 |
| __CVP__           | Portal 2026.3.1 <br> Appliance 7.2.0 <br> Sensor 1.4.4 | December 12, 2026 <br> July 2, 2026 <br> November 13, 2026 |
| __TerminAttr__     | 1.47.0 | October 30, 2026 |
| __CV-CUE__         | 2026.3.1 | December 9, 2026 |
| __WiFi AP__         | 22.1.6F | November 13, 2026 |
| __VeloCloud SD-WAN__ | Orchestrator 7.0.1.2 <br> Gateway 7.0.0 <br> Edge 7.0.1 | December 10, 2026 <br> July 3, 2026 <br> October 30, 2026 |
| __DMF__           | 8.11.0 | December 3, 2026 |
| __Arista NDR__     | 5.4.8 | June 2, 2025 |

[View All Latest Software Updates](https://www.arista.com/en/support/software-download){: .md-button .md-button--primary target="_blank" }


--- 

## __*Software Recommendations*__


|  Software    | Version      |  Release Date |
| :-----------: | :-----------: | :-----------: |
| __EOS__           | 4.36.4M | December 16, 2026 |
| __CVP__           | Portal 2026.3.1 <br> Appliance 7.2.0 <br> Sensor 1.4.4 | December 12, 2026 <br> July 2, 2026 <br> November 13, 2026 |
| __CV-CUE__         | 2026.3.1 | December 9, 2026 |
| __WiFi AP__         | 21.6.1M-10 | October 29, 2026 |
| __VeloCloud SD-WAN__ | Orchestrator 6.4.2.18 <br> Gateway 6.4.4.2 <br> Edge 6.4.5.0 | December 10, 2026 <br> November 9, 2026 <br> December 16, 2026 |

---


## __*Security Advisories and Field Notices*__


![Image Placement](img/Security_image_2.png)

*Stay informed on the latest platform security and field notice updates. For more information on Arista's statement on AI-Enhanced Security and Resilience regarding Mythos and project Glasswing, [click here.](https://www.arista.com/assets/data/pdf/glasswing/QA-Project-Mythos-Glasswing.pdf){: target="_blank" }*

### **Security Advisories**
* To View the **Latest Arista PSIRT Advisories**, click the following link — [Arista PSIRT Advisories](https://www.arista.com/en/support/advisories-notices){: target="_blank" } <br> 


* **Are you a CloudVision Customer?** Leverage the following workflow to remediate PSIRTs affecting your EOS devices <br> 
       - Configure **Event Notifications** to be alerted as new PSIRTs are released — [CloudVision Event Notifications](https://www.arista.io/help/articles/events-configure-notifications){: target="_blank" } <br>
       - View the **Compliance Dashboard** to see a list of impacted devices, an overview of each CVE, and remediation next steps — [CloudVision Compliance Dashboard](https://www.arista.io/help/articles/devices-compliance-bug-cve){: target="_blank" } <br>
       - Upgrade EOS devices using the **Software Management Studio** to resolve threats from impacted devices — [CloudVision Software Management Studio](https://www.arista.io/help/articles/provisioning-studios-built-in-software){: target="_blank" } <br>    


* **Not a CloudVision Customer?** Leverage the Arista ANTA PSIRT CLI workflow to generate a report that illustrates which CVEs are impacting your devices — [ANTA PSIRT CLI Feature](https://anta.arista.com/stable/security-advisory/usage/){: target="_blank" } <br> 
       - Visit **Labs.Arista.com** to try out the ANTA PSIRT CLI Feature Today — [ANTA PSIRT Assessment Lab](https://labs.arista.com/labs#tech-lib-tab-no-module){: target="_blank" } <br>


### **Field Notices**
- **Access Point updated default maintenance version** — [Field Notice 0152](https://www.arista.com/en/support/advisories-notices/field-notice/25290-field-notice-0152){: target="_blank" } <br> *(December 15, 2026)*
- **End of support for Internet Key Exchange version 1 (IKEv1) in Arista EOS** — [Field Notice 0151](https://www.arista.com/en/support/advisories-notices/field-notice/25287-field-notice-0151){: target="_blank" } <br> *(December 10, 2026)*
- **Arista EOS is deprecating the SSH DSA algorithm** — [Field Notice 0150](https://www.arista.com/en/support/advisories-notices/field-notice/25274-field-notice-0150){: target="_blank" } <br> *(December 3, 2026)*
- **Internet Key Exchange version 1 (IKEv1) deprecated in Arista Wi-Fi** — [Field Notice 0149](https://www.arista.com/en/support/advisories-notices/field-notice/25230-field-notice-0149){: target="_blank" } <br> *(December 1, 2026)*


<br>

[View All of the Latest Advisories & Notices](https://www.arista.com/en/support/advisories-notices){: .md-button .md-button--primary target="_blank" }


---


## __*Product Updates*__

![Image Placement](img/Product_image.png)

*Stay up to date on all new Arista Product Releases, as well as End of Sale/End of Support Notices.*

### **New Product Releases** 
* **Q4 2026** — [Rack-Scale Architectures for Scale-Up and Scale-Out AI Fabrics ](https://www.arista.com/en/company/news/press-release/24818-pr-20261007 ){: target="_blank" }

###  **End of Sale / End of Software Support**
- **October 27th, 2026** — [DCA-DM-AN660](https://www.arista.com/en/support/advisories-notices/endofsale){: target="_blank" }
- **October 23rd, 2026** — [EOS-4.31 Train](https://www.arista.com/en/support/advisories-notices/endofsale){: target="_blank" }
- **October 6th, 2026** — [2025.1 Train](https://www.arista.com/en/support/advisories-notices/endofsale){: target="_blank" }



<br>

[View All Latest End of Sale & Support Notices](https://www.arista.com/en/support/advisories-notices/endofsale){: .md-button .md-button--primary target="_blank" }


---

## Did You Know? 
Arista has revamped their certifications! The new **Arista Certified Engineer (ACE)** program is now organized by specific tracks like Cloud Data Center, Campus, and Automation to better align with your job role.

![Image Placement](img/ACE.png)

[Start your ACE journey now](https://www.training.arista.com/){ .md-button .md-button--primary target="_blank" }



---
## *Your Pacific Northwest Regional Team is Here to Support Your Success.* 

![Image Placement](img/Arista_Banner.png)


---
<div style="background-color: #f8f9fa; border-left: 5px solid #004a99; padding: 20px; margin-top: 30px;">
  <h3 style="color: #004a99; margin-top: 0;">Let's Connect</h3>
  <p>Thanks for reading! Your local Arista team is here to help you navigate your evolving network needs. Reach out anytime to <a href="mailto:pnw@arista.com">pnw@arista.com</a> for more information or technical guidance. Until next month—stay connected!</p>
  <a href="mailto:pnw@arista.com" class="md-button md-button--primary">Contact Your Local Team</a>
</div>
