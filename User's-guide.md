# User Interface
For programs that use the "official" application interface (as encapsulated in the KTApplication and associated classes) a user sets options in a program using either a configuration file, or command-line options.  Both of these mechanisms allow the user to change the parameters of a program without recompiling any code.

Before getting to the configuration files or command-line options, there are three important built-in command line options that all users should be aware of:
* **-h [--help]** -- Print the help message for the executable and exit.
* ** --help-config -- Print the help message after reading the configuration file; additional command-line options are shown which can be used to modify values read in from the file.
* **-v [--version]** -- Print the version information for the executable and exit.
* **-c [--config-file] /path/to/config/file.json** -- Specifies the path to the configuration file that should be used.

## Configuration Files
Configuration files in Katydid are formatted using JSON.  All standard JSON notation, with the exception of arrays, are supported.  The parameters in a configuration file are organized into blocks with curly brackets.  Parameters appear as comma-separated name-value pairs, where the name is a string in quotes, and the value can be a quoted string, an integer or floating-point number (floating-point numbers should NOT end in a decimal), a boolean ("true" or "false" without quotes), or a nested block of parameters.

Here is an annotated example of a JSON-based configuration file:

                                         // Comments can either follow the double-forward slash, on the same line.
                                         /* Or they can be placed between slash-asterisk and asterisk-slash
                                            on multiple lines */
    
                                         // Nesting is done with blocks in curly brackets.
    
    {                                    // Files should start with an opening bracket, and end with a closing bracket.
        "test-configurable":             // name of the first block of parameters -- this name is specified in the executable.
        {                                // the value for "test-configurable" is a nested block of parameters
            "int-data": 5,               // an integer value
            "double-data": 50,           // a floating-point value. "50", "50.0", "50.135481", etc are ok; "50." would produce an error.
            "string-data": "It works!"   // a string value (in quotes!)
            "bool-data": true            // a boolean value
        },                               // the closing bracket ends the parameter block; if more parameters follow, there should be a comma after the bracket.
     
        "nested-data":
        {
            "single-data":222,
        
            "sub-data":                  // here is a parameter block nested inside another block.
            {
                "single-data":111,
                "multi-data":345,        // Some parameters can be specified multiple times, depending on how the information is used.
                "multi-data":567,
                "multi-data":789
            }                            // this closing bracket does not have a comma following it, because there are no parameters after it.
        }
    }

As mentioned in the above example, some parameters can be specified multiple times; other cannot.  For example, the input filename for the egg processor should only be specified once.  If it is specified multiple times within a configuration file, there is no guarantee which value will be used.  On the other hand, you can specify multiple correlation pairs for the correlator to use.  The same name ("corr-pair") is used to specify each pair.

## Command-Line Options
The built-in options are discussed above.  Those are available for any program using Katydid's application interface.

Other command-line options can be added by various parts of the code to provide short-cuts for setting certain parameters.  Generally there are also configuration-file options available that can set the same parameters; Command-line options always take precedence over settings from a configuration file.  The command-line options available for an application can be found using the -h (--help) command-line option.

### Modifying Configuration-File Parameters from the Command Line
Even if an application or a class does not specify a command-line option for modifying a certain parameter, it is still possible to set that parameter from the command line.  When a configuration file is read, all of the parameters specified therein become available as configuration-file options.  The entire nested address of the parameter is used as the command-line-option name.  To see how this works, choose an application, and pass it a configuration file (using -c), and the --help-config.  The configuration file will be read in so that the available options are known, and then the help message will be printed, and the program will exit.