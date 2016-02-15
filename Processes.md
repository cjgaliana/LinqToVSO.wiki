# Processes
Processes contain configuration settings for team projects.

All the examples will assume that you have created a VSO Context 

`var context = new VsoContext(account, username, password);`

## Get a list of processes

`var processes = await context .Processes.ToListAsync();`

## Get a process
`var process = await context .Processes.Where(x=>x.Id == processId).ToListAsync();`
