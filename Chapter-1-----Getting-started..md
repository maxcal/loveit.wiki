## 1.1 Who is this tutorial for?
This is not a basic rails tutorial for complete newbies. Rather its intended to pickup where those leave off. You should have a grasp of the basics of building rails applications and the ruby language.

If you want a complete basic rails tutorial I would recommend:

- [Try Ruby](http://tryruby.org/)
- [Getting Started with Rails](http://guides.rubyonrails.org/getting_started.html)
- [M. Hartl's Rails Tutorial book](https://www.railstutorial.org/book)

This tutorial covers two very common tasks; adding comments to a blog type application and adding a like system. 

Its an opinionated tutorial for an opinionated framework. If you don't like it - tough cookie.

## 1.2 Getting Help
Please turn to the good folks at [stackoverflow](https://stackoverflow.com/) for general questions or debugging help.

For actual errors in the tutorial or improvements raise an issue here on Github.

##  1.3 Installation

### 1.3.1 Requirements
- ruby 2.3.1p112
- PostgreSQL 9.2 +
- GIT
- direnv (recommended)


### 1.3.2 Recommended reading
Make sure you have a ruby version manager such as [RVM](https://rvm.io/) or [https://github.com/rbenv/rbenv](rbenv).

Instructions for installing Postgres can be found on https://www.postgresql.org. The app is setup to work out of the box with `postgres.app`. If you require a username/password I would recommend you do it [by setting `ENV["DATABASE_URL"]`](http://guides.rubyonrails.org/configuring.html#configuring-a-database). You can do so with [direnv](https://direnv.net/).

## 1.4 Using the tutorial
Start by cloning the repository:

```$ git clone https://github.com/maxcal/loveit.git```

http://guides.rubyonrails.org/configuring.html#configuring-a-database

This tutorial is split into git branches which each contain the starting point for a single chapter. So checkout the first chapter:

```$ git checkout chapter-1```

Then we need to install the required gems:

```$ bundle install```


## 1.5 The starting point

For the sake of brevity this tutorial starts with a simple microblogging system where users can create posts. users can also edit and destroy posts which they have authored.

It uses [Devise](https://github.com/plataformatec/devise) for authentication (who's who) and [Pundit](https://github.com/elabs/pundit) for authentication (who can do what).

The tests are written in RSpec. You can run the specs once with `bin/rspec spec` or run a continuous testing environment with `bin/guard`.

Enough with the introductions. On to [Chapter 2](chapter-2-comments)



