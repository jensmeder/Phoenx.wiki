

# General
* All file paths are relative to the location of the specification file (`pxproject`)
* File patterns are processed by Rubys `Dir.glob` function and support the syntax described in the [documentation](http://ruby-doc.org/core-2.4.0/Dir.html#method-c-glob) 

# Project Reference

Project specification files (`.pxproject`) are used to describe the structure of a project and define meta-data to generate a Xcode project.

```ruby
Phoenx::Project.new do |spec|

	# Used as the project file name
	spec.project_name = ""


	# Add additional configurations. "Debug" and "Release" are created by default.
	# 
	# Parameters:
	#	name: Name of the configuration
	#	type: The type of the build configuration used to populate the build
    #         settings, must be :debug or :release.
	spec.configuration "name", :type

	# Set xcconfig files for project wide settings
	# 
	# Parameters:
	#	key: 	Name of the configuration as defined 
	#			with `spec.configuration` (or "Debug" / "Release")
	#	value: 	Path to an xcconfig file
	spec.config_files["configuration_name"] = "path/to/config.xcconfig"


	# List of files which get executed before the project gets generated
	spec.pre_install_scripts = []

	# List of files which get executed after the project got generated
	spec.post_install_scripts = []


	# List of files and file patterns
	# which are added to the project but not copied into the application bundle
	spec.support_files = []


	# When true, changes are avoided when regenerating the project file which is 
	# useful when tracking it under version control.
 	# When you see a "Generated duplicate UUIDs" warning after enabling this option, 
 	# please create a bug report at https://github.com/jensmeder/Phoenx/issues.
	spec.deterministic_project = false


	# Add a target
	#
	# Parameters:
	# 	name: 		Name of the target
	#	type: 		Type of the target. Right now only `:framework` and `:application` are supported
	# 	platform:	Platform that is supported by the target. Can be `:ios` or `:osx`
	#	version:	Platform version that is supported by the target. E.g. `'9.0'`
	spec.target "name", :type, :platform, 'version' do |target|

		# List of files and file patterns
		# which are added to the target as source files (e.g. Objective C (`.h`, `.m`) and Swift files)
		# and therefore compiled when building the targfet
		target.sources = []

		# List of files and file patterns
		# which are added to the project and will be part of the 
		# application/framework bundle when building the target
		target.resources = []

		# List of files and file patterns
		# which are added to the project but not copied into the application bundle
		target.support_files = []


		# List of files
		# which are added as dynamic frameworks and 
		# copied to the application/framework bundle when building the target
		target.frameworks = []

		# List of files
		# which are added as static libraries and 
		# copied to the application/framework bundle when building the target
		target.libraries = []

		# List of dynamic frameworks provided by the system (e.g. `CFNetwork`)
		target.system_frameworks = []

		# List of static libraries provided by the system
		# without the `lib` prefix. (e.g. `c++`)
		target.system_libraries = []


		# Add dependent Xcode projects
		#
		# Parameters:
		#	name: 	Name of the project
		#	embed: 	If the project should be embedded in application/framework
		#	path:	Path to the Xcode project file
		target.dependencies "name", true, "path/to/project.xcodeproj"


		# List of scripts which are executed before building the application/framework
		#
		# Parameters:
		#	name: The name that is shown when executing the script
		#	code: The script code which is executed 
		target.pre_build_scripts = [{:name => "name", :script => "code"}]

		# List of scripts which are executed after building the application/framework
		#
		# Parameters:
		#	name: The name that is shown when executing the script
		#	code: The script code which is executed 
		target.post_build_scripts = [{:name => "Tname", :script => "code"}]
		

		# List of files and file patterns
		# which are marked as private headers
		target.private_headers = []

		# List of files and file patterns
		# which are marked as project headers
		target.project_headers = []

		# List of files and file patterns
		# which are marked as public headers
		target.public_headers = []

		# File path where an umbrella header should be generated to
		# Includes a list of imports of project and public headers  
		target.umbrella_header = "path/to/UmbrellaHeader.h"

		# Module name
		# When defined the imports in the umbrella header will have the form
		# `#import <Module/Header.h>` in comparison to `#import "Header.h"`
		target.module_name = ""


		# Add a test target
		#
		# Parameters:
		# 	name: 		Name of the target
		target.test_target "name" do |test_target|
		
			# See above
			test_target.sources = []
			test_target.resources = []
			test_target.support_files = []
			test_target.frameworks = []
			test_target.libraries = []
			test_target.system_frameworks = []
			test_target.system_libraries = []
			test_target.dependencies = []
			test_target.pre_build_scripts = []
			test_target.post_build_scripts = []
			
		end


		# Add a scheme
		#
		# Parameters:
		# 	name: 		Name of the scheme
		target.scheme "name" do |scheme|

			# The name of the configuration used when archiving the application/framework
			scheme.archive_configuration = "configuration_name"

			# The name of the configuration used when running the application/framework
			scheme.launch_configuration = "configuration_name"

		end
	
	end

end
```

# Workspace Reference

Workspace specification files (`.pxworkspace`) are used to define a set of projects which are combined in a Xcode workspace.

```ruby
Phoenx::Workspace.new do |ws|

	# Name of the workspace
	ws.name = "name"

	# Set the main Phoenx project
	#
	# The path has to contain a `.pxproject` file which is used to
	# generate an Xcode project which is then included in
	# the Xcode workspace. 
	#
	# The workspace is located next to the project file and
	# shares the same name. 
	#
	# Parameters:
	# 	name: Name of the project
	#	path: Path to the folder where the Phoenx project is located
	ws.main_project "name", "path/to/project/folder"
       
	# Add a Phoenx project
	#
	# The path has to contain a `.pxproject` file which is used to
	# generate an Xcode project which is then included in
	# the Xcode workspace. 
	#
	# Parameters:
	# 	name: Name of the project
	#	path: Path to the folder where the Phoenx project is located
	ws.project "name", "path/to/project/folder"

end
```