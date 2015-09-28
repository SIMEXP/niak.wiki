## How to do a Niak release
Niak has its releasing utilities inside the `util/` directory
[[Here is how to use it|RELEASING NIAK]]

## Debugging NIAK Pipelines

First check for failed jobs in the logs folder:
```matlab
path_logs = '/data/logs/';
psom_pipeline_visu(path_logs,'failed')
```

Change directory to the logs folder and load the pipeline jobs:
```matlab
cd(path_logs)
pipe = load('PIPE_jobs');
```

Then select the failed job:
```matlab  
  job = pipe.<failed_job_name>;
```

Look for the function that generated the error:
```matlab  
job.command
```

Search for the function path then open it in a script editor (ex: vim):
```matlab  
which <function_name>
vim   <function_path_name>
```

figure out which line in function is problematic then put stop point :
```matlab    
  dbstop('<function_name>',<line_number>);
```

Run the job, and it will start the debugging mode after stopping in the breakpoints you already set:
```matlab  
  psom_run_job (job)
```

## Find problems in a comparison test

When running niak_test, to check if csv files have outputs different than 1.0000 or 0.0000

    />$ grep -nE  ",[0-1]\.0*[1-9]+" *.csv