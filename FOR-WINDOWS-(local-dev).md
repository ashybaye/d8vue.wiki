1. First, copy the content of the “all” folder found at C:\cptserver\repo\{project_name}\ htdocs\sites\all\ to your local project folder at C:\cptserver\www\ {project_name} \sites\all\
1. Delete the “all” file in the repo at C:\cptserver\repo\{project_name}\ htdocs\sites\all\
1. Run command: mklink /J “C:\cptserver\repo\{project_name}\ htdocs\sites\all\” “C:\cptserver\www\ {project_name} \sites\all\”
