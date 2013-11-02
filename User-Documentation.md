#summary Discusses conversion of user documentation from XSHL to reStructuredText

= Goal =

We are in the process of migrating the XaoS help system to [http://docutils.sourceforge.net/rst.html reStructuredText] format that is processed using [http://sphinx.pocoo.org/ Sphinx].  

= Motivation =

Our  user manual is currently written in a crippled subset of HTML that we dubbed XSHL, which was missing many features necessary for maintaining modern, attractive documentation, such as images, internet hyperlinks, and mathematical formulas.  We would also like to use a more light-weight markup language that is more pleasant to edit.

With these goals in mind, we set out to find a better format for the documentation.  After spending quite some time researching both MediaWiki and DokuWiki, I am convinced there is no easy way to use either of them to generate offline documentation.  All the solutions I found are either broken, overly complex, or incomplete. Therefore, I have settled on the reStructuredText format and the Sphinx document generator as the best option for maintaining the documentation going forward.  

Sphinx was developed by the Python project for their documentation, and it uses the reStructuredText format, which is a markup language very similar to wiki text.  It can output results as HTML, PDF, Windows Help, and Qt Help.  It supports all the important things that are missing from the current help format, such as tables, images, and internet hyperlinks.  It can also convert LaTeX math markup into image files that get included in the HTML output.  We can use this to document the formulas used by the different fractal types. 


= Completed Tasks =

==XSHL to reStructuedText Conversion==
I have already converted the xaos.hlp file from XSHL to reStructuredText.  We already had a script to convert the XSHL to HTML. Then it was just a matter of cleaning it up with tidy and converting it with [http://docutils.sourceforge.net/sandbox/xhtml2rest/xhtml2rest.py xhtml2rest.py].  I hacked a bit on xhtml2rest.py 
roles. This got me about 80% of the way there.   After that, I have been slowly doing the necessary manual cleanup to get the rest of the way there.  

  * My [http://xaos.svn.sf.net/viewvc/xaos/trunk/help/restconv?revision=376&view=markup restconv conversion script] and my [http://xaos.svn.sf.net/viewvc/xaos/trunk/help/xhtml2rest.py?revision=376&view=markup modified version of xhtml2rest.py] are located in the [http://xaos.svn.sf.net/viewvc/xaos/trunk/help help] directory of the source tree. 

  * reStructuredText source files are located in the [http://xaos.svn.sourceforge.net/viewvc/xaos/trunk/help/rest/ help/rest] directory of the source tree. 
 
  * As my changes to the documentation progress, I am uploading periodic builds of the documentation [http://xaos.sourceforge.net/doc-trunk/ here]. 


= Remaining Tasks =

The documentation still needs a more work before it is ready, and we have to complete the following tasks before we can use the documentation in a release of XaoS:

==Build the table of contents==
The Sphinx sources need a clearly-defined TOC tree that incorporates all the pages.

==Add index entries for all menu items and commands==
Currently menu items and commands are not indexed.  We need to add index directives for each page that describes a command or menu item.

==Add support for Apple HTML Help Writer==
This should be easily adapted from the HTML help writer since they can both use the same basic HTML format.  The big thing that is needed is adding an HTML anchor like {{{<a name="target"></a>}}} anywhere I have an internal hyperlink target like {{{.. _target:}}}. Apple's Help Indexer uses these anchors to index the help files and provide context sensitive help. However, Sphinx currently outputs {{{<span id="target"}}} instead of {{{<a name="target">}}}.  It seems that this behaviour is pretty deeply imbedded in the reStructuredText processor, so it might be faster to just change it in the HTML output using a sed script.

==Add support for hidden context-sensitive help targets to the Microsoft HTML Help writer==
This isn't strictly necessary since commands and menu items are indexed, but it would be nice to have.

Microsoft uses [http://msdn.microsoft.com/en-us/library/ms670173(VS.85).aspx ALinks] to provide hidden context sensitive help targets.  These are basically hidden index entries that can be used to pull up a specific help page using the API.  I think it will be similar to  providing context sensitive help for Apple HTML Help, except instead of embedding {{{<span id="target">}}} tags, I'll be embedding custom object tags. It might be easier to change this after the fact using a sed script than changing the way Sphinx/reStructuredText works.

==Add support for hidden context-sensitive help to the Qt Help writer==
Similar to the item above, this would be nice to have.  Qt Help Projects use a {{{<keyword id="target">}}} tag for this purpose.  See the [http://doc.trolltech.com/4.5/qthelpproject.html Qt Help Project documentation] for more details.  It would be nice to output hyperlink targets {{{.. _target}}} as hidden keywords.

==Further Cleanup==
Additional cleanup to the documentation.

= Getting Involved =

The new documentation is located in the help/rest directory of the source tree.  In order to generate the output, you will need to install Sphinx.  Visit the Sphinx homepage for installation instructions and more information on the new documentation format.

Once Sphinx is installed, documentation can be converted into any of the output formats Sphinx supports using the included Makefile. Type "make" to get usage instructions.