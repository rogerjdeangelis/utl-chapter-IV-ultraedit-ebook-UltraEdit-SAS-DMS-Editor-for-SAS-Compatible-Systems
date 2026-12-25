 	/*--- promote to production
	c:/utl/utl-chapter-IV-ultraedit-ebook-UltraEdit-SAS-DMS-Editor-for-SAS-Compatible-Systems.sas 
	---*/   
	 
	 UltraEdit SAS DMS Editor for SAS Compatible Systems 
	 Ultra-edit Workflow repositories
             
     https://github.com/rogerjdeangelis/utl-chapter-I-configuration-and-ultraedit-setup-for-sas-compatible-systems
     https://github.com/rogerjdeangelis/utl-chapter-II-ultraedit-key-mapping-for-sas-compatible-systems
     https://github.com/rogerjdeangelis/utl-chapter-III-ultraedit-macros-javascript-for-sas-compatible-systems
     https://github.com/rogerjdeangelis/utl-chapter-IV-ultraedit-ebook-UltraEdit-SAS-DMS-Editor-for-SAS-Compatible-Systems   
     https://github.com/rogerjdeangelis/jnr-alpha-version-jenner-analytics-windows-binary-calling-python-using-ultraedit-proof-of-concept
     https://github.com/rogerjdeangelis/jnr-alpha-version-jenner-analytics-windows-binary-calling-R-using-ultraedit-proof-of-concept
 
     Notepad++
     https://github.com/rogerjdeangelis/utl-altair-slc-setup-notepad-plus-plus-editor-for-running-slc-programs
     https://github.com/rogerjdeangelis/utl-altair-slc-setup-notepad-plus-plus-editor-for-running-slc-programs
     https://github.com/rogerjdeangelis/utl-setup-notepad--editor-for-use-with-wps-altair-sas
 
	 NOTE: Jenner v1.5.110 (build v1.5.110+13530c7ccc.20261030T030012Z)
	 
	 Removed this from javascript, save_program_in_line_2, updated on github
     UltraEdit.messageBox(
       "Saved copy to:\r\n" + targetFile
      );
    to eliminate the the popup message when saving.

	 NOTE: Jenner does not remove the work directory and create a new
    fresh work directory each time you run.
    If you want a fresh directory for each run use the following CLI.
    I suggest you put the following CLI on one line.
    
    Note I removed -work option and substituted set "JENNER_WORK=D:\wpswrk"
	
    One line
    cmd /c "set "JENNER_WORK=D:\wpswrk" & type nul > "C:\jnr\current.log" & type nul > "C:\jnr\current.lst" & jenner -sysin "C:\jnr\runsas_selection.sas" -print "C:\jnr\current.lst" -log "C:\jnr\current.log" -sasautos "c:\otojnr" -autoexec "C:\otojnr\autoexec.sas" -sasuser "C:\etc" > "C:\slc\console_output.txt" 2>&1"

    Breakdown
    cmd /c "set "JENNER_WORK=D:\wpswrk" & type nul
     > "C:\jnr\current.log" & type nul
     > "C:\jnr\current.lst" & jenner
       -sysin "C:\jnr\runsas_selection.sas"
       -print "C:\jnr\current.lst"
       -log "C:\jnr\current.log"
       -sasautos "c:\otojnr"
       -autoexec "C:\otojnr\autoexec.sas"
       -sasuser "C:\etc" > "C:\slc\console_output.txt" 2>&1"
    
    Here is what the temporary work will look like
    
    NOTE: Directory to clean = D:\wpswrk\c4ddaa8d-e870-4ae1-923d-efc5bbf63e
	 Too long to post, see
	 https://github.com/rogerjdeangelis/utl-chapter-IV-ultraedit-ebook-UltraEdit-SAS-DMS-Editor-for-SAS-Compatible-Systems

     Decided not to use 'User tools 1" (basically just press cntrl-a, to select all, then ctrl-alt r to run entire program, no need for a separate tool.)
	 You need to edit the run_select.js script first, change lines 3 to 5 with:
	 
	 var tempProgram = "C:\\jnr\\runsas_selection.sas";
     var logFile = "C:\\jnr\\current.log";
     var lstFile = "C:\\jnr\\current.lst";
	 
     Then edit the cmd
	 To  'Run Entire Program, user tools #1' and just open  C:\jnr\current.log, C:\jnr\current.lst, and C:\jnr\current.sas and use the following command to run highlighted code and entire program. To run entire program, just press cntrl-a and then cntrl-alt-r. This runs the entire program without overlaying log and list windows. The open windows are automatically refreshed.

	cmd /c "type nul > "C:\jnr\current.log" & type nul > "C:\jnr\current.lst"" & jenner -sysin "C:\jnr\current.sas" -print "C:\jnr\current.lst" -log "C:\jnr\current.log" -sasautos "C:\otojnr" -autoexec "C:\otojnr\autoexec.sas" -sasuser "C:\etc" -work "D:\wpswrk" > c:\slc\console_output.txt 2>&1
	
	Same with Run hilighted  slc code, just select all to submit entire program
	cmd /c "type nul > "C:\jnr\current.log" & type nul > "C:\jnr\current.lst"" & wps -sysin "C:\jnr\current/sas" -print "C:\jnr\current.lst" -log "C:\jnr\current.log" -sasautos "C:\wpsoto" -autoexec "C:\otojnr\autoexec.sas" -sasuser "C:\etc" -work "D:\wpswrk" > c:\slc\console_output.txt 2>&1

	 
	 When submitting your SLC or JNR program with Ctrl+Alt+J, make sure your focus is on c:\jnr\current.sas window.
	 If the title bar has an asterisk(unsaved program), c:\jnr\current.sas*, press, ctrl+S.
	 Also, a save will not be done if the code did not change; this is also true for 'promote to production)
	 When using triple keys, do not press all three at once; hit Ctrl+Alt (I use a very slight hesitation, then J).

	 In 'Jenner v1.5.66 (build v1.5.66+32248522a7.20260831T065030Z.x86_64-pc-windows-msvc)' there is a slight change in the CLI.

		 --autoexec="c:/otojnr/autoexec.sas" (-- and = instead of just -)
		 --work "d:/wpswrk" (--)
		 
		 CLI
		 jenner  "c:/jnr/runsas_selection.sas" --sasautos "c:/otojnr" --autoexec="c:/otojnr/autoexec.sas" -log "c:/jnr/current1.log" -print "c:/jnr/current1.lst" --work "d:/wpswrk" -rsasuser	 

	 Markdown file
	 https://github.com/rogerjdeangelis/utl-chapter-IV-ultraedit-ebook-UltraEdit-SAS-DMS-Editor-for-SAS-Compatible-Systems/blob/main/an-ultraedit-sas-dms-editor_3.md               
	 
	 PDF  
	 https://github.com/rogerjdeangelis/utl-chapter-IV-ultraedit-ebook-UltraEdit-SAS-DMS-Editor-for-SAS-Compatible-Systems/blob/main/an-ultraedit-sas-dms-editor_3.pdf

	Temporary fix to add program source statements, sysin, to the log
	------------------------------------------------------------------

	/--- Add this to the end ofyour autoexec. For now it only works with run_selection java script.    ---*/
	/*---c:/jnr/runsas_selection.sas is hardcoded. This is sysyin. getoption(sysin) is being worked on ---*/

	options nosource;
	data _null_;
	  infile "c:/jnr/runsas_selection.sas";
	  input;
	  rec=put(_n_,5. -r);
	  putlog rec _infile_;
	run;
	options source;


	Note My Untraedit CLI in User tools is

	Note -initstmt "%echolog;" does not work when shelling out from ultraedit, bit does
	wotk from the dos command window?

	cmd /c "type nul > "C:\jnr\current1.log" & type nul > "C:\jnr\current1.lst"" &
	jenner -sysin "C:\jnr\runsas_selection.sas"
	-print "C:\jnr\current1.lst"
	-log "C:\jnr\current1.log"
	-sasautos "C:\otojnr"
	-autoexec "C:\otojnr\autoexec.sas"
	-sasuser "C:\etc"
	-work "D:\wpswrk"
	-initstmt "%echolog;" > c:\slc\console_output.txt 2>&1   

	 Workflow repositories
				 
	 https://github.com/rogerjdeangelis/utl-chapter-I-configuration-and-ultraedit-setup-for-sas-compatible-systems
	 https://github.com/rogerjdeangelis/utl-chapter-II-ultraedit-key-mapping-for-sas-compatible-systems
	 https://github.com/rogerjdeangelis/utl-chapter-III-ultraedit-macros-javascript-for-sas-compatible-systems
	 https://github.com/rogerjdeangelis/utl-chapter-IV-ultraedit-ebook-UltraEdit-SAS-DMS-Editor-for-SAS-Compatible-Systems   
	 https://github.com/rogerjdeangelis/jnr-alpha-version-jenner-analytics-windows-binary-calling-python-using-ultraedit-proof-of-concept
	 https://github.com/rogerjdeangelis/jnr-alpha-version-jenner-analytics-windows-binary-calling-R-using-ultraedit-proof-of-concept
	 
	 If you want all the settings used in the github repositories, download and install the settings.
	 Advanced > Backup Settings > Restore   
		
	 
	 Here is the final Cheat Sheet
	 
		 Window Functions
			 1  Ctrl+C Copy, Ctrl+V Paste, Ctrl+X Cut, Ctrl+Z Undo, Ctrl+Y redo
			 2  Shift+ Mouse Wheel Shifts Text left and right     


	 Remember UE should look like this and match your CLI

	 /**********************************************************************************/
	 /*    C:\slc\current.lst     |     c:\slc\current.sas    |    c:\slc\current.log  */
	 /*                           |                           |                        */
	 /* ..                        |                           |                        */
	 /**********************************************************************************/

	FYI: If an empty 'command output' window pops up whith 'user tools', 
	go to advanced>user tools> select a tool and open 'output' tab and turn off 'capture output'.
	This works because I have defined destinations for log and lst.

	Note: Advanced>user toold>Configure    
		  The order of the tools have builtin Mappings
		  1st Tool Is mapped to Ctrl+shift+1
		  2nd Tool Is mapped to Ctrl+shift+2	

	My lack of understanding has led to some issues with the 1:1 relation between user tool position 
	in the list of tool and Ctrl+shift+#, so I swtched to Ctrl+Alt+#.	

	I have found that [col]/onoff in thr bottom line is crucial. I turn it off(o blue border) when
	saving program copying and pasting whole lines. [COL] to block copies, alt drag a block
	of code then past ay cursor.

	 Enhanced Key Mappings ( I have reserved Ctrl+Alt+ for user key mappings )
	  1  Ctrl+Alt-T        Tile 3 windows lst, sas, log. You can customize further ie docked find
	  2  Ctrl+A Ctrl+Alt+R Jenner Run entire program with Jenner Aalytics (user tool Jnr -no script needed )
	  3  Ctrl+Shift+R      Jenner Run Highlighted Code run_selection.js (I use ctrl+Alt+R)
	  4  Ctrl+Alt+4        WPS Run Entire Program (no script needed - user tool slc)
	  5  Ctrl+A Ctrl+Alt+4 WPS Run Highlighted code (run_selectioslc.js - I use Alt+Ctrl+4)
	  6  Ctrl+Alt+2        Save Program using line 2 of program (do not need user tools - advanced all scripts see below)
	  7  Ctrl+Alt+L        Clear Log and Lst	(do not need user tools - advanced all scripts see below)
	  8  Ctrl+Alt+P        Python Run (run_selectionpy.js)
	  9  Ctrl+Alt+N        R Run (run_selectionr.js)
	 10  Ctrl+A Space      Clear any window
	 11  Ctrl+A Ctrl+S     Save ( chapter II shows how to add versioning)
	 12  F12               save as
	 13  Cltrl+F           Docked small persistent find box (very usefull)
	 14  Alt+F3            Find (note if you have selected text, only that text will be seaarched)
	 15  Ctrl+R            find/replace (note if you have selected text, only that text will be seaarched)
	 16  Ctrl+G            Go to line
	 17  Ctrl+F5           Convert selected text to lowercase
	 18  Alt+F5            Convert selected text to uppercas
	 19  Ctrl+Shift+D      Duplcate line
	 20  Ctrl+E            Delete Line
	 21  Ctrl+Alt+E        Mutiple consecutive spaces to one space
	 22  Ctrl+B            Select matching [()] - plase cursor before bracket and ctrl+b
	 23  F3                Search Forward(easier than repeated clicls on NEXT in find replace)
	 24  Ctrl+F3           Search backward
	 25  Ctrl+Home         Cursor at the top of editor (not the top of the visible window)
	 26  Ctrl+End          Cursor to the bottom of the editor
	 27  ctrl+Shift+End    Delete All lines to end of file in editor
	 28  Ctrl+H            Toggle Hex Mode
	 29  Ctrl+\            trim leading spaces works on selected lines or entire text
	 30  Ctrl+N            Open an additional editor window
	 31  Ctrl+K            Spell Check
	 32  Ctrl+shift+F      Find in files
	 33  F7                Insert datetime at cursor
	 34  F5                Capitalize the first letter of each word
	 35  Alt+\             Counts all the words in the entire program
	 36  Ctrl+Q            Quick File Open
	 37  Ctrl+O            Open a File
	 38  Ctrl Shift F4     Close all Files Ope
	 39  Alt+F12           Save All Open Files
	 40  Ctrl+Shift+P      Command Pallete (had to do it twice)
	 41  F1                HelpHelp
	 42  F9                Run Dos Command
	 43  F10               Run Windows Progra
	 44  CTRL+F11          Trim Leading Spaces
	 45  Ctrl+p            PrintPrint
	 46  Ctrl+M            Play Macro
	 47  Alt+F11           Compare files
	 48  Ctrl+J            Flow lines (sas TF in prefix area, highlight lines ctrl-J)
	 49  box               Create box template using autocomplete (edit>insert template)
	 50  Ctrl+Alt+L        Clear log and list (may have a line of residual text?)
	 51  Tab               Tab 4 spaces see below
	 52  Ctrl+Alt+C        Center Justify see below
	 53  Ctrl+Alt+L        Left Justify see below
	 54  Ctrl+Alt+I        Renter Justify see below
	 55  Ctrl+Alt+8        Comment out a block of existing code
	 56  Ctrl+A then Tab   Shift entire program 4 spaces
	 57  View>Ruler        Ruler at top of editor
	 58  Click [COL]       [COL] is the very bootom line in UE
	 59  Trim Trailing     advanced>settings>filehandling> checj Trim trailing spaces on save
	 60  Ctr+Alt+B         Toggle [COL] on/off the bottom line of UE
	 61  Ctrl-0            Make sure windows clipboard is active (fix issue if botom line has another clipboard active - Kn NN,Col NNN, C8<-8th clipboard)	 

		 
	 Macros             
	  1  Ctrl+Alt+E       Reduce mutiple blanks to single blank udes perl expressions.             
						  Works on mutiple lines with shiftAlt +column mode 
	 Javascript					 
	  1 Clear log and list (that does not rely on a CLI - Just pure Javascript)
		Save this script in C:\Program Files\IDM Computer Solutions\UltraEdit\scripts\loglstslc.js	
						  var files = [
							  "C:\\slc\\current.log",
							  "C:\\slc\\current.lst"
						  ];             
									   
						  for (var i = 0; i < files.length; i++) {           
							  UltraEdit.open(files[i]);             
									   
							  UltraEdit.activeDocument.selectAll();          
							  UltraEdit.activeDocument.deleteText();         
							  UltraEdit.save();             
						  }             
		Advanced>all scripts>add
		Script: loglstslc.js
		HotKey: Ctrl+Alt+N
		OK
		Thats it
		
	  2 Javascript (run highlighted script)
		Download run_selectionslc.js from this repository and save in
		C:\Program Files\IDM Computer Solutions\UltraEdit\scripts\runselectionslcslc.js	
		Advanced>user tools>configure>
		Menu item name: SLCCommand Line
		wps c:/slc/current.sas -sasautos "c:/wpsoto" -log "c:/slc/current.log" -print "c:/slc/current.lst" -work "d:/wpswrk" -sasuser c:\etc -autoexec c:/wpsoto/autoexec.sas > c:\slc\console_output.txt 2>&1
		Working directory: c:/slc
		If this is the second tool in the list of tools at the bottom it will be assigned to ctrl+shift+2
		apply>ok
		Advanced>all scripts>add 
		Script: rin_selectionslc.js
		HotKey: Ctrl+Shift+2
		ok
		Highlight code and hit ctrl+Shift+2
		
	 Templates                        
						  edit > insert template > modify template > Sas 9 Modified            
	  1  box_             Ctrl + SPACE turn auto complete on. After you type box_ a blue box          Mi
									  
						   /*==========================================================================*/            
						   /*                                                                          */            
						   /*==========================================================================*/               
	   
	  2 aa4              Insert four blank lines
						 edit > insert template > modify template > Sas 9 Modified 
						 click on the green plus sign 
						 under templates give the template a name, like 'aa4' to add
						 four lines, in the contents boxhit enter four times 
						 then click on OK make, thats it, however  sure
						 autocomplete is on. see 1 in templates above
						 
	  3 Javascrpting      also see Chapter III
						 
	  User Tools (execute your program in any application that has an CLI)	
	  
		  Advanced > User Tools > Configure  
		Menu Item Name: Jenner	
		  Command Line:
		  jenner "c:/jnr/current.sas" -sasautos "c:/otojnr" -log "c:/jnr/current.log" -print "c:/jnr/current.lst" -work "d:/wpswrk"  -rsasuser c:\etc -autoexec c:/otojnr/autoexec.sas > c:\jnr\console_output.txt 2>&1
		Working directory:C:/jnr/current
		This CLI is automatically mapped to ctrl+shift+1 if jenner is first inter in the bottom box
		
		Note you should have three windows open ,c:/jnr/current.lst,c:/jnr/current.log,c:/jnr/current.sas
		You also need automaticall update files when changes set, I think it is the default or
		advanced>settings>file handling>file change>detection>automaticall detect file chagenges.
			
	   Miscellaneous  
	   
	   0 Create a macro that inserts four lines  
		 Advanced > go to macro section and click on the small triange next to configue
		 select on create macro insert rour lines
		 
				  
	   1.  Autosave all open files every minute            
			Advanced > Settings > File Handling > Save            
			Automatic Save Time: 1 (change 0 to one)            
				
	   2.  Assign four spaces to the tab key            
				   
		   Advanced → Settings → Editor → Word Wrap/Tab Settings            
		   Select extension for settings or default: Select sas from the pull down menu            
					  
		   Use spaces in place of tabs; Check this            
					  
		   Tab Stop value: 4            
		   Indent spaces: 4            
					  
	   3.  Right, Left or Center Text                
				   
			Advanced > Settings                                   
						 
			Find: Key Mapping            
			Commands: CenterJustify            
			Press New Multi Key: Ctrl+Alt+C            
			Assign            
						
			Find: Key Mapping            
			Commands: LeftJustify            
			Press New Multi Key: Ctrl+Alt+L            
			Assign                           
									   
			Find: Key Mapping            
			Commands: RightJustify             
			s New Multi Key:  Ctrl+Alt+I            
			 Assign                           
					   
			You need column mode to define the width of the line            
			Remember the last line in the UE displays            
												   
			For Help, press F1                                    ln1,col80,C0 DOS utf-8 INS COL            
																							 ===            
			If COL has a blue border column mode is on, without the blue border it is off            
			Toggle COL on.            
				   
			View > Ruler                     
																							  
			0........10.......20...                          .......80            
								  
			Highlight the block from start to col 80  and enter ctrl+Alt+C.            
			You should see ln1,col80 at the very botom of UE display.            
							  
			This is the first Line            
				DMS Link UE            
			Roger                               
							   This is the first Line                                         
										 DMS Link UE                                              
											Roger                                                       
	   4.  Left Align a Block Of Lines               
						 
			 You need column mode on (don't forget to turn of after alignment)            
							 
			 Advanced > Settings               
																			   
			 Find: Key Mapping            
			 Commands: LeftAlign            
			 Press New Multi Key: Ctrl+Alt+,  (The < is above the comma)            
			 Assign                  
								 
			 HighlLight this block of text and Ctrl+Alt+,                     
			   This is the first Line             
						  DMS Link UE                  
							Roger                                    
										  
			   This is the result            
										  
			   This is the first Line                            
			   DMS Link UE                        
			   Roger                              
					
			   TURN COLUMN MODE OFF            
						   
	   5.  Comment a Block of SAS Code             
						 
			   Find: Key Mapping            
			   Commands: LeftAlign            
			   Press New Multi Key: Ctrl+Alt+8  (The asterisk is above)            
			   Assign                  
								   
			   Hifhlight             
										   
			   proc print data=sashelp.zipcode(obs=3);            
			   Run;               
						 
			   Ctrl+Alt+8             
						 
			   /*              
			   proc print data=sashelp.zipcode(obs=3);
			   Run;   
				  */
		6.   SAS highlighting (you should have downloade sas.uew or used the github version)	
			  file directory: C:\Program Files\IDM Computer Solutions\UltraEdit\wordfiles	
			  Advanced>settings>edotor display>
			  enable highlighting		 
			  installed wordfiles: SAS 9 Modified
					  
