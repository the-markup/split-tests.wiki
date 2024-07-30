When making a new release:

1. Update versions in:  
   * `split-tests.php`
   * `readme.txt`
   * `package.json`
   * `composer.json`
2. `npm run grunt`
3. `npm install`
4. `docker compose exec web composer --working-dir=wp-content/plugins/split-tests update`
5. Commit updates
6. Tag release: `git tag [release]`
7. Push tag: `git push [release]`
8. [Draft a new release](https://github.com/the-markup/split-tests/releases/new)