# Projects and teams

All the examples will assume that you have created a VSO Context 

`var context = new VsoContext(account, username, password);`

## Get a list of team projects
Get the team projects in the account.

`var projects = await context.Projects.ToListAsync();`

## Get a project's source control provider
Get a team project's capabilities to see whether it uses Git or TFVC for source control.

`var projects = await context.Projects
                    .Include(Project.CapabilitiesKey)
                    .ToListAsync();`

## Get the teams in a team project

1. Get a list of teams in a team project.
2. Get the members of a team.

` var teams = await context.Teams.Where(x => x.ProjectId == currentProject.Id).ToListAsync();`

## Get the project collection
Each team project is in a project collection. Right now, a Visual Studio Team Services account just has one project collection named "DefaultCollection" so you can use that assumption when you call other APIs. You can also look up the collection.

## Create a team project
In the current version of Linq2VSO, is it not possible to create data, only consume it