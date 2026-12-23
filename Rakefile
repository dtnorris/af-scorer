require "rake/testtask"

if ENV["BUILDKITE"] == "true"
  require "bundler"

  desc "Run the scorer suite with pinned public specifications in Buildkite"
  task :test do
    Bundler.with_unbundled_env do
      system({ "BUILDKITE" => nil }, "bash", ".buildkite/scorer-tests.sh", exception: true)
    end
  end
else
  # Local test convenience; explicit selections and Buildkite pins stay authoritative.
  ENV["AF_SOURCE_MD_ROOT"] ||= File.expand_path("../af-source-md", __dir__)
  ENV["AF_TEST_SPEC_ROOT"] ||= File.expand_path("../af-specification-md", __dir__)

  Rake::TestTask.new do |t|
    t.libs << "lib"
    t.libs << "test"
    t.pattern = "test/**/*_test.rb"
    t.warning = false
  end
end

task default: :test
