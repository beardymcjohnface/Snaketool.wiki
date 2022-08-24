# Customising your Snaketool

I've cookiecuttered the template, now what?

First, install it as a python module `cd my_snektool && pip install -e .` so that you can easily run, rerun, rererun while developing your launcher.
Next, build your pipeline in the `workflow` dir.
The example simply uses a `Snakefile` and `config.yaml` but you should add a directory for conda environments, rules files, etc. following [Snakemake best practices](https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html#distribution-and-reproducibility).

Finally, open up `__main__.py` in your favourite Python IDE and get to work!

## Recommended reading

Familiarising yourself with the [Click command line interface for Python](https://click.palletsprojects.com/en/8.1.x/) will help you through this guide.

## Adding common command line options

If you have command line options that you want to use in more than one subcommand, you can add them to `common_options()`.
Let's add an option to define a temporary directory

```diff
 def common_options(func):
     options = [
         click.option('--output', help='Output directory', type=click.Path(),
                      default='my_snaketool.out', show_default=True),
+        click.option('--temp', help='Directory for temporary files', type=click.Path(),
+                     default='my_snaketool.out', show_default=True),
         click.option('--configfile', default='config.yaml', help='Custom config file', show_default=True),
         click.option('--threads', help='Number of threads to use', default=1, show_default=True),
         click.option('--use-conda/--no-use-conda', default=True, help='Use conda for Snakemake rules',
                      show_default=True),
         click.option('--conda-frontend',
                      type=click.Choice(['mamba', 'conda'], case_sensitive=True),
                      default='my_snaketool', help='Specify Conda frontend', show_default=True),
         click.option('--conda-prefix', default=snake_base(os.path.join('workflow', 'conda')),
                      help='Custom conda env directory', type=click.Path(), show_default=False),
         click.option('--snake-default', multiple=True,
                      default=['--rerun-incomplete', '--printshellcmds', '--nolock', '--show-failed-logs'],
                      help="Customise Snakemake runtime args", show_default=True),
         click.argument('snake_args', nargs=-1)]
     for option in reversed(options):
         func = option(func)
     return func
```

## Customising subcommands
The subcommand `run()` launches the main pipeline `Snakefile`.
This also demonstrates all the available options when calling the `run_snakemake()` function.

Most of the customisation you will probably want to do will be to add command line arguments that will be added to the configuration.
* Add new args as click options
* define them when calling the subcommand script
* add them to the `merge_config` dictionary.

That's it! The new options will be available within the Snakemake `config` dictionary.

```diff
 ### Add new options to the run subcommand ###

 @click.command(epilog=help_message_extra, context_settings={"ignore_unknown_options": True})
 @click.option('--input', '_input', help='Input file/directory', type=str, required=True)
+@click.option('--search', type=click.Choice(['fast', 'slow'], case_sensitive=False), default='fast', help='Search setting', show_default=True)
 @common_options
-def run(_input, configfile, output, threads, use_conda, conda_frontend, conda_prefix, snake_default, snake_args, **kwargs):
+def run(_input, search, temp, configfile, output, threads, use_conda, conda_frontend, conda_prefix, snake_default, snake_args, **kwargs):
     """Run My Snaketool"""
     copy_config(configfile, system_config=snake_base(os.path.join('config', 'config.yaml')))
    
     merge_config = {
         'input': _input,
         'output': output,
+         'search': search,
+         'temp': temp
     }
     run_snakemake(
         snakefile_path=snake_base(os.path.join('workflow', 'Snakefile')),
         configfile=configfile,
         merge_config=merge_config,
         threads=threads,
         use_conda=use_conda,
         conda_frontend=conda_frontend,
         conda_prefix=conda_prefix,
         snake_default_args=snake_default,
         snake_extra=snake_args,
     )
```

## Adding new subcommands
Adding new subcommands is relatively easy.
Use run() as a template and strip out what you dont want.
Say we have a super simple Snakemake script for installing the databases.
Let's make it available with an install subcommand, e.g. `my_snaketool install ...`
We will only keep the common options for running Snakemake.
* Create an installation Snakemake script: `workflow/install.smk`
* Create new subcommand function (use 'run()' as a template): `install()`
* Update the function doc string, which will become the help message for the subcommand

```diff
 ### Copy the run subcommand from above and adapt it for the new install subcommand ###

 @click.command(epilog=help_message_extra, context_settings={"ignore_unknown_options": True})
-@click.option('--input', '_input', help='Input file/directory', type=str, required=True)
-@click.option('--search', type=click.Choice(['fast', 'slow'], case_sensitive=False), default='fast', help='Search setting', show_default=True)
 @common_options
+def install(threads, use_conda, conda_frontend, conda_prefix, snake_default, snake_args, **kwargs):
-def run(_input, search, temp, configfile, output, threads, use_conda, conda_frontend, conda_prefix, snake_default, snake_args, **kwargs):
+    """Install databases"""
-    """Run My Snaketool"""
-    copy_config(configfile, system_config=snake_base(os.path.join('config', 'config.yaml')))
-    
-    merge_config = {
-        'input': _input,
-        'output': output,
-        'search': search,
-        'temp': temp
-    }
     run_snakemake(
+        snakefile_path=snake_base(os.path.join('workflow', 'Install.smk')),
-        snakefile_path=snake_base(os.path.join('workflow', 'Snakefile')),
-        configfile=configfile,
-        merge_config=merge_config,
         threads=threads,
         use_conda=use_conda,
         conda_frontend=conda_frontend,
         conda_prefix=conda_prefix,
         snake_default_args=snake_default,
         snake_extra=snake_args,
     )
```
Lastly, add this function name to click's list of commands.
Note the order of commands is preserved in the click help message.

```diff
 cli.add_command(run)
+cli.add_command(install)
 cli.add_command(config)
```
Check that it works:
```text
$ my_snaketool

My Snaketool version 0.1.0

Usage: my_snaketool [OPTIONS] COMMAND [ARGS]...

  For more options, run: my_snaketool command --help

Options:
  --help  Show this message and exit.

Commands:
  run     Run My Snaketool
  install Install databases
  config  Copy the system default config file

```