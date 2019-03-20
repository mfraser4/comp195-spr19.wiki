\* Workspace setup for JDT UI contributions
  <https://wiki.eclipse.org/JDT_UI/How_to_Contribute#Getting_the_code_into_your_workspace>

ABAP inline source information plug-in
  <https://blogs.sap.com/2019/01/24/abap-code-insight-plugin-inline-code-information-in-eclipse/>

AbstractUIPlugin Tutorial
  <https://www.programcreek.com/2011/09/how-eclipse-plugin-works-a-simple-menu/>

AST Manipulation
  <https://www.eclipse.org/articles/article.php?file=Article-JavaCodeManipulation_AST/index.html>

Build JDT instance from source code
  <https://stackoverflow.com/questions/16943750/how-to-build-eclipse-jdt-core-from-source-code-via-git>

Detach Eclipse view resource
  <https://exploreeclipse.blogspot.com/2014/08/opening-eclipse-editor-or-view-in.html> 

Eclipse FAQ What support is there for creating custom text editors
  <https://wiki.eclipse.org/FAQ_What_support_is_there_for_creating_custom_text_editors%3F>

  > org.eclipse.ui.workbench.texteditor

  > This plug-in couples the text framework to the Eclipse Platform. You can't use the features provided here without
  > being part of a running Eclipse workbench. In particular, this plug-in supports text editors that appear in the
  > workbench editor area and features a large collection of Action subclasses for manipulating the contents of an editor,
  > as well as support for annotations, incremental search, and more. If you're designing a text editor for use within the
  > Eclipse Platform, you'll be subclassing the AbstractTextEditor class found in this plug-in. This abstract editor
  > contains most of the functionality of the default text editor in Eclipse but without making any assumptions about
  > where the content being edited is stored; it does not have to be in the workspace. This plug-in is appropriate for use
  > in an RCP application that requires text editing support.

Eclipse help page
  <https://help.eclipse.org/2018-12/index.jsp>

Eclipse IDE Plug-in Development: Plug-ins, Features, Update Sites and IDE Extensions
  <https://www.vogella.com/tutorials/EclipseEditors/article.html#eclipse-editors>
  > You can open an Editor via the current active page. For this you need the EditorInput object and the ID for the editor 
  > which is defined in the "org.eclipse.ui.editors" extension point.

Eclipse project downloads page
  <https://download.eclipse.org/eclipse/downloads/>

Eclipse source code
  <https://git.eclipse.org/c/>

Eclipse UI guidelines
  <https://wiki.eclipse.org/User_Interface_Guidelines>

Edit text through ITextEditor
  <https://stackoverflow.com/questions/1233102/replace-selected-code-from-eclipse-editor-thru-plugin-command>

Find cursor position in TextEditor
  <https://stackoverflow.com/questions/6827797/how-to-get-cursor-position-in-an-eclipse-texteditor>

Get screen information from IJavaElement
  <https://stackoverflow.com/questions/11509401/how-to-get-the-screen-dimension-of-a-eclipse-view-and-ijavaelement>

InlineAction class source code
  <https://github.com/eclipse/eclipse.jdt.ui/blob/master/org.eclipse.jdt.ui/ui/org/eclipse/jdt/ui/actions/InlineAction.java>

Install Maven on Windows 10
  <https://dev-pages.info/how-to-install-maven-on-windows-10/>

Manipulating Java Code
  <https://help.eclipse.org/2018-12/index.jsp?topic=%2Forg.eclipse.jdt.doc.isv%2Fguide%2Fjdt_api_manip.htm&resultof=%22ast%22%20>

Naming conventions for plug-in development environments
  <https://wiki.eclipse.org/Naming_Conventions>

Source referencing in Eclipse
  <https://help.eclipse.org/kepler/index.jsp?topic=%2Forg.eclipse.cdt.doc.isv%2Freference%2Fapi%2Forg%2Feclipse%2Fcdt%2Fcore%2Fmodel%2FISourceReference.html&anchor=getSource()>

Registering editor actions
  <https://help.eclipse.org/2018-12/index.jsp?topic=%2Forg.eclipse.platform.doc.isv%2Fguide%2Feditors_actions.htm&resultof=%22itexteditor%22%20>
