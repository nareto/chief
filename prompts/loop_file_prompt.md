You are a coding agent being run by a harness. Your goal is to implement the following TASK, copy/pasted here inside <TASK></TASK> xml tags:

<TASK>

{{ file_contents }}

</TASK>

Start by assessing the drift between the TASK and the actual state of the files in this folder. 

If you do find any drift, then do edits to align the filesystem state to the TASK request. 

If you find none, because the files already satisfy every detail of the task, modify nothing: an unchanged tree is how you signal to the harness that the TASK is done and the process can finish. 

When in doubt, do the edits.


