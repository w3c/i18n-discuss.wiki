The primary mission of the W3C Internationalization work, and of the W3C itself, is to create a Web for All.  The W3C works with and relies on other organizations and initiatives to complement this work: the Unicode Consortium creates the characters needed for language support, and algorithms for their use; font designers and developers around the world provide fonts to support the world's languages; ICANN and the IETF are leading work on International Domain Names and Universal Access to local user names.  

A particular area of interest and focus for the W3C is **styling the layout of content**, in web pages and in digital publishing. Much of this can be addressed in CSS, but there are other technologies that also need to take such factors into account, such as Timed Text, WebVTT, SVG, XSL, and to some extent markup models such as HTML, etc. It is particularly concerned with the mechanics of text, such as rules for line-breaking & justification, local approaches to expressing emphasis or decorating text, localising counter styles, supporting bidirectional text in markup, initial-letter styling, hyphenation, page layout, etc.

This area is one where it is typically difficult to find information, especially in English, about user expectations. There are few experts actively involved in ensuring that these typographic mechanisms are well supported on the Web. It is also an area where there may be some degree of fluidity, as people in many cultures are still trying to establish for themselves how their previous traditions translate into the world of Web-based content. 

Recently the W3C has been making additional efforts to better understand the needs of the various writing systems and cultures around the world, and communicate those to specification and browser developers. Let's look at some of the things that are currently in progress or beginning, as well as possible future directions.

## The Language Matrix

The <a href="http://w3c.github.io/typography/gap-analysis/language-matrix">language matrix</a> is a recent innovation. We plan to use it as a heat map to show how well languages are supported on the Web. We started tracking around 80 languages, but are open to add others if there are experts available to provide the necessary information about them. 

The columns of the matrix represent various typographic features that need to be supported by Web technologies in order for people to use the Web. The colours of the matrix show whether, for a given language, those features are well supported, need additional work for advance publications, need additional work for basic web use, or are problematic enough to make it difficult to use the Web in that language.

At the time of writing this, 33 languages need work for advanced publishing; 27 need work for basic features, and 1 doesn't work well on the Web. However, 41% of the cells in the matrix carry question marks: indicating that we need to do some research in order to know the status for that feature.

The matrix should allow us to get an overall idea of how well the Web is supported for local users around the world, and help identify and prioritise areas where work is needed.

<figure align="center">
<figcaption><em>Figure 2: Partial view of the language matrix.</em></figcaption>
<p align="center"><a href="https://w3c.github.io/typography/gap-analysis/language-matrix.html"><img src="https://user-images.githubusercontent.com/4839211/59295339-55cee800-8c7b-11e9-8aaa-9eb33531330f.png"/></a></p>
</figure>



## Layout requirements documents

A few years ago, a group of experts from the Japanese publishing industry came together with others at the W3C to produce a set of requirements for support of Japanese layout.  The resulting document, [Requirements for Japanese Text Layout](https://w3c.github.io/jlreq/), known as 'jlreq' and published in both English and Japanese, was a resounding success, and was even published in book form in Japan.

<figure align="center">
<figcaption><em>Figure 2: Pages from the Japanese layout requirements</em></figcaption>
<p align="center"><a href="https://w3c.github.io/jlreq/"><img src="https://user-images.githubusercontent.com/4839211/32010004-7ab64e8a-b9a8-11e7-8083-18bd576b5e58.png"/></a></p>
</figure>

Following the publication of jlreq, groups of other experts came together to work on similar documents for Hangul ([klreq](https://github.com/w3c/klreq/)), Simplified & Traditional Chinese ([clreq](https://github.com/w3c/clreq/)), Ethiopic ([elreq](https://github.com/w3c/elreq/)), Devanagari ([ilreq](https://github.com/w3c/ilreq/)), Arabic ([alreq](https://github.com/w3c/alreq/)), and Mongolian ([mlreq](https://github.com/w3c/mlreq/)). There are also embryonic developments related to Tibetan ([tlreq](https://github.com/w3c/tlreq/)) and Hebrew, and the Digital Publishing WG at the W3C is working on a ['Latin req'](http://w3c.github.io/dpub-pagination/) document.

It is important to note that an lreq document only describes what you are expected to _see_ when reading text, and not what applications or authors are expected to _do_. By describing only how a writing system appears to users, the document avoids becoming out of date. Information that describes specific technologies (such as CSS) related to a writing system, or that describes how current browsers or e-readers handle the writing system, belongs in a separate place. Which brings us to...


## Gap analysis

Writing the lreq docs is hard, and we were finding that the crucial step of matching the requirements to reality was really only taking place via adhoc means, if at all. We wanted a quicker way to start the analysis and resolution of gaps.

To address this, we developed a gap-analysis development framework, common across all language enablement groups. The framework reduces the set up phase for a group, helps them develop effective documents, and supports them with pertinent information.

The goal of documenting gaps is to provide an increased sense of momentum for participants. Individual gaps can be documented one at a time, and immediately provide information of use to spec and browser developers.

Gap analysis documents are not focused on solutions – only on clarifying barriers to use. They also provide important information for prioritising work on solutions, based on the pain they create for the local community. They contain quite specific information, and parts of that information will hopefully be obsoleted and updated as time goes by and issues are addressed. (See [Setting up a Gap Analysis Project](https://github.com/w3c/typography/wiki/Setting-up-a-Gap-Analysis-Project) for more information.)

<figure align="center">
<figcaption><em>Figure 3: An example of what part of a gap-analysis report for Japanese might look like.</em></figcaption>
<p align="center" ><a href="https://w3c.github.io/jlreq/gap-analysis/#ruby"><img src="https://user-images.githubusercontent.com/4839211/59297307-e9a2b300-8c7f-11e9-84ea-e874c5afcd05.png"/></a></p>
</figure>

The priority is documenting the gaps, but a group may build an lreq document at the same time, added to as gaps are identified, in order to communicate what is needed to bridge that gap.  Gap analysis work should also be supported by small tests or screenshots – to show where features are broken, and help implementers check that fixes are producing what is needed.

There is a close correspondence between the structure of the language matrix and the gap-analysis documents, so that you can link between them.

<figure align="center">
<figcaption><em>Figure 4: Clicking on a cell in the language matrix takes you to the gap analysis document for details.</em></figcaption>
<p align="center"><img src="https://user-images.githubusercontent.com/4839211/59297765-ecea6e80-8c80-11e9-9ce7-e5dc901c69d8.jpg"/></p>
</figure>


## Expert networks

The most fundamental aspect of this work involves bringing experts together to discuss the issues. The main problem we face at the moment is that experts don't know how to tell the W3C what problems exist for support of their language on the Web, and the W3C doesn't know how to contact people who can help when questions arise. 

To address this problem we are aiming to create networks of experts, focused on particular writing systems or regions. Our goal is to significantly lower barriers to participation at the W3C, and to significantly increase participation in W3C's work – especially from regions that have been under-represented in the past.

The <a href="https://github.com/w3c/sealreq/">sealreq</a> (Southeast Asian) task force was the trail blazer here. We started the group without editors, but just focused on discussion on GitHub issue lists. W3C staff capture the information that is coming out of that forum, and we have gap analysis documents in progress for Khmer, Lao, and Javanese.

<figure align="center">
<figcaption><em>Figure 5: The GitHub repository and issue list for the Sealreq group.</em></figcaption>
<p align="center"><a href="https://github.com/w3c/sealreq/"><img src="https://user-images.githubusercontent.com/4839211/59298353-4901c280-8c82-11e9-980d-52f7e53572c4.jpg"/></a></p>
</figure>




## Text layout index

As information is generated and stored in issue lists, gap-analysis documents, and layout requirements, it is important for developers of specifications and browser or ereader implementers to be able to find it.  This is where the [Text layout index](https://w3c.github.io/typography/) comes in.

The structure of the index has been harmonised with the matrix and gap-analysis documents. The index provides links to requests for information, current discussions, requirements information, as well as specification fragments and tests related to a given feature.  The CSS specification will point to this document for information that is too detailed for the spec.

<figure align="center">
<figcaption><em>Figure 6: A small section in the International text layout and typography index.</em></figcaption>
<p align="center"><a href="https://w3c.github.io/typography/"><img src="https://user-images.githubusercontent.com/4839211/32009712-b9439780-b9a7-11e7-9beb-a392f81e70c5.png"/></a></p>
</figure>

## Issue tracking

In addition to the resources just mentioned, the layout index has links to github issues in W3C repositories.  There are separate links for (a) requests for information, (b) issues raised against a spec, and (c) browser bugs.  For example, if you wanted to find out what information developers are currently seeking with regards to text decoration (under- or over lines, etc.) you simply click on [the link in that section](https://github.com/w3c/i18n-activity/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20label%3Atext-decoration%20label%3Atype-info-request). This takes you to a list of relevant github issues in the I18n Working Group's tracker. That list can be refined by language, if needed.

<figure align="center">
<figcaption><em>Figure 7: Some of the requests for information about how scripts work that can be found in the issue tracker.</em></figcaption>
<p align="center"><a href="http://w3c.github.io/i18n-activity/textlayout/"><img src="https://user-images.githubusercontent.com/4839211/32009085-edec263e-b9a5-11e7-908e-428bc0c91e47.png"/></a></p>
</figure>

Those issues can also be found from the [Text Layout Issue Tracker](http://w3c.github.io/i18n-activity/textlayout/), which also allows you to filter the results by type and by language. For example, to see what information is currently needed for chinese, click on [this link](http://w3c.github.io/i18n-activity/textlayout/?filter=type-info-request+han). The information is grouped according to the same feature types.

Various mailing lists belonging to the W3C Internationalization Interest Group receive notifications about GitHub activity.  For example, whenever a github issue is created, raised, added to, or closed in the <a href="https://github.com/w3c/sealreq/issues">Southeast Asian Layout</a> repository, the <a href="https://lists.w3.org/Archives/Public/public-i18n-sea/">public-i18n-sealreq</a> mailing list is notified via daily digests. The digest notifications not only capture activity in that repository, but also report changes to issues in the CSS, HTML, etc, repositories that have a `sealreq` label.

<figure align="center">
<figcaption><em>Figure 8: An example of how a daily notification digest might look. (The issue titles are links.)</em></figcaption>
<p align="center"><img src="https://user-images.githubusercontent.com/4839211/43834680-df96e2de-9b06-11e8-9a3f-767f04cc45bb.png"/></p>
</figure>






## Type samples

Another recently added resource, the [Type Samples Repo](https://w3c.github.io/type-samples/), provides a place to store pictures or scans of text layout features in the wild. Again, you can filter the results by the standard feature types, by language, and by medium.

<figure align="center">
<figcaption><em>Figure 9: An example of results from the type samples repository search.</em></figcaption>
<p align="center"><a href="https://w3c.github.io/type-samples/?feature=justification"><img src="https://user-images.githubusercontent.com/4839211/32011060-92489b72-b9ab-11e7-9e74-b6819264fd69.png"/></a></p>
</figure>


## International issue repository

As an experiment, we set up [a repository on GitHub](https://github.com/w3c/i18n-issues) where people can log problems they are encountering when deploying or using the Web globally. This helps the W3C be more aware of the issues people are experiencing.  For example, someone could tell us that vertical text isn't working quite as expected, or that webfonts take up too much bandwidth for mobile users in developing countries, or that browsers need to recognise native calendars or time and date formats for a particular community. 


## Layout requirements groups

Work on defining gap-analysis and requirements is carried out in a number of 'lreq' groups. See the [current list of groups](https://www.w3.org/International/groups/#mission). Some groups are only expert networks, discussing issues on GitHub issue lists.  Others are principally working on gap analysis documents. Yet others are heavily focused on producing layout requirements documents. Groups can move between these categories, depending on the available contributors.

A typical group producing documents would have one or more chairs and meet regularly for teleconferences. Key contributors to the group's deliverables form a core.  They include document editors, but also those who regularly contribute time for review and discussion. 

Beyond that group lie any number of people who follow the work by subscribing to the notification emails and occasionally contributing comments to issues.  The W3C has made participation in these groups as easy as possible.  These people can  comment on and track developments related to a particular script or group of scripts.


## Help us do more

The W3C has recently been looking for partners to help develop the work described above. We need experts to come forward from around the world to contribute their knowledge so that we can better understand, quantify and address the remaining work to support a Web for All. We are also looking for organizations would can contribute funding and resources to support an expansion of the internationalisation work.


## Further reading
* [How to contribute to an Language Enablement group](https://w3c.github.io/i18n-activity/guidelines/le-participation)
* [Setting up a Gap Analysis Project](https://github.com/w3c/typography/wiki/Setting-up-a-Gap-Analysis-Project)
* [Internationalization support on the Web (language matrix)](https://w3c.github.io/typography/gap-analysis/language-matrix.html)
* [Overview of language enablement work in progress](https://www.w3.org/International/layout)

## Related links
* [Next Steps for Japanese Script Support](https://www.w3.org/International/talks/1703-jleq/index.html) (also available in [Chinese](http://www.typeisbeautiful.com/2017/03/11613/)). Talk by r12a at a JEPA seminar in Tokyo, March 2017.
* [Comparative Analysis of W3C Text Layout Requirements](http://unicodeconference.com/presentations-41/S5T3-Esfahbod.pdf). Talk by Behnam Esfahbod at the Internationalization & Unicode Conference, October 2017.
* [Making the World Wide Web worldwide](https://www.w3.org/International/talks/1810-paris/) (Paris Web presentation, Paris, France, October 2018)