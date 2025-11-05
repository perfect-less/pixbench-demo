project(
  'demo', 'cpp',
  version: '0.0.1',
  default_options: [
    'c_std=c11',
    'cpp_std=c++11',
    'default_library=static',
    ]
  )

pbengine_dep = dependency('pixel-bench-engine')

# cmath
add_project_arguments('-D_USE_MATH_DEFINES', language: 'cpp')

sources = []
includes = []

# Imports
fs = import('fs')

# Handle game subdir, compile demo if demo is set using -Ddemo=<demo-name>
demo_name = get_option('demo')
if demo_name == ''
  error('You need to set -Ddemo option')
else
  if fs.exists(join_paths(demo_name, 'meson.build'))
    subdir(demo_name)   # demo sources
  else
    error('Demo "' + demo_name + '" does not exist')
  endif
endif


# windows specific settings
link_args = []
if host_machine.system() == 'windows'
  link_args += '--static'
endif

# executable
executable(
  'game', sources,
  dependencies: [pbengine_dep],
  link_args: link_args,
  include_directories: includes
)
