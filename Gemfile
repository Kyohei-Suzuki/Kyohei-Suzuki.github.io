source "https://rubygems.org"

# GitHub Pages の組み込みビルダーは github-pages gem 以外の依存を受け付けない。
# プラグインは _config.yml の plugins に書く（github-pages に同梱されているものだけ使える）。
gem "github-pages", group: :jekyll_plugins

# ローカルで `bundle exec jekyll serve` を使うために必要（Ruby 3+）
gem "webrick", "~> 1.8", group: :development

gem "wdm", "~> 0.1.0" if Gem.win_platform?
