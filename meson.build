project(
  'forge-sparks',
  version: '1.1.0',
  meson_version: '>= 0.63.0',
  license: 'MIT',
)

if get_option('profile') == 'development'
  profile = 'Devel'
  vcs_tag = run_command('git', 'rev-parse', '--short', 'HEAD', check: true).stdout().strip()
  if vcs_tag == ''
    version_suffix = '-devel'
  else
    version_suffix = '-@0@'.format(vcs_tag)
  endif
else
  profile = ''
  version_suffix = ''
endif

application_id = 'com.mardojai.ForgeSparks@0@'.format(profile)
version = meson.project_version() + version_suffix

prefix = get_option('prefix')
bindir = prefix / get_option('bindir')
libdir = prefix / get_option('libdir')
datadir = prefix / get_option('datadir')
pkgdatadir = datadir / application_id

gnome = import('gnome')
i18n = import('i18n')

tsc = find_program('tsc', required: true)
tsconfig = files('tsconfig.json')

conf = configuration_data()
conf.set('GJS', find_program('gjs').full_path())
conf.set('version', version)
conf.set('profile', profile)
conf.set('app_id', application_id)
conf.set('prefix', prefix)
conf.set('libdir', libdir)
conf.set('datadir', datadir)
conf.set('bindir', bindir)

# Install node dependencies
cachedir = get_option('cachedir')
if cachedir == ''
  cachedir = meson.project_build_root() / 'npm-cache'
endif

npm = find_program('npm')
npm_ci = custom_target(
  command: [npm, 'ci', '--prefix', meson.project_source_root(), '--cache', cachedir],
  console: true,
  depend_files: files('package-lock.json'),
  output: 'npm-ci',
)

subdir('data')
subdir('src')
subdir('po')

install_symlink(
  meson.project_name(),
  pointing_to: pkgdatadir / application_id,
  install_dir: bindir,
)

gnome.post_install(
  glib_compile_schemas: true,
  gtk_update_icon_cache: true,
  update_desktop_database: true,
)
