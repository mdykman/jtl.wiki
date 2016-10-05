     $ jtl --help
     JSON Transformation Language 0.9.43
      $ jtl  [options ...] [arg1 ... ]

       JTL is a language, library, tool and service for parsing, creating and transforming JSON data
         see: https://github.com/mdykman/jtl/README.md

       options:
     
       -h --help     print this help message and exit
       -V --version  print jtl version
       -c --config   specify a configuration file
       -i --init     specify an init script
       -v --verbose  generate verbose output to stderr
       -l --log      set the log level, one of: trace, debug, info, warn, or error (default:warn)
       -x --jtl      specify a jtl file
       -d --data     specify an input json file
       -D --dir      specify base directory (default:.)
       -e --expr     evaluate an expression against input data
       -o --output   specify an output file (cli-only)
       -r --repl     open an interactive console (not impl)
       -t --threads  set the paralellism level (default:20)
       -s --server   run in server mode (default port:7718)
       -p --port     specify a port number (default:7718) * implies --server
       -b --bind     bind network address * implies --server (default:0.0.0.0)
       -k --canonical        output 'canonical' JSON (enforce ordered keys)
       -n --indent   specify default indent level for output (cli default:3, server default:0)
       -Q --dequote  allow well formed keys to be unquoted
       -S --syntax-check     syntax check only, do not execute
       -a --array    parse a sequence of json entities from the input stream, assemble them into an array and process
       -B --batch    gather n items from a sequence of JSON values from the input stream, processing them as an array
       -z --null     use null input data (cli-only)