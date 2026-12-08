# frozen_string_literal: true

# pg 1.7.x ships a precompiled binary that requires GLIBC >= 2.33; CI runs
# Ruby 3.0/3.1 on Debian bullseye (GLIBC 2.31), so pin pg < 1.7 for that version.
PG_VERSION = (Gem::Version.new(RUBY_VERSION) < Gem::Version.new("3.2")) ? ["~> 1.5", "< 1.7"] : ["~> 1.5"]

# Test without any framework
appraise "agnostic" do
end

# Test with latest Ruby on Rails
appraise "rails.6" do
  gem "rails", "~> 6"
  gem "benchmark"
  gem "bigdecimal"
  gem "mutex_m"
  gem "tsort"
  gem "pg", *PG_VERSION
end

appraise "rails.7" do
  gem "rails", "~> 7"
  gem "bigdecimal"
  gem "mutex_m"
  gem "pg", *PG_VERSION
end

if RUBY_VERSION >= "3.2"
  appraise "rails.8" do
    gem "rails", "~> 8"
    gem "bigdecimal"
    gem "pg", *PG_VERSION
  end
end

appraise "redlock.1" do
  gem "redlock", "~> 1.3"
end

appraise "connection_pool.2" do
  gem "connection_pool", "~> 2.0"
end

if RUBY_VERSION >= "3.2"
  appraise "connection_pool.3" do
    gem "connection_pool", "~> 3.0"
  end
end

appraise "postgres" do
  gem "activerecord"
  gem "pg", *PG_VERSION
end

appraise "mysql" do
  gem "activerecord"
  gem "mysql2", "~> 0.5"
  gem "trilogy"
end

appraise "sequel" do
  gem "sequel", "~> 5.0"
  gem "pg", *PG_VERSION
  gem "mysql2", "~> 0.5"
end
