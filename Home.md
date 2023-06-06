## cias-api repo standards

### It is recommended 
1. [Read guidelines](https://github.com/HTD-Health/cias-api/wiki/Guidelines);
1. Use an [overcommit](https://github.com/sds/overcommit) tool;
1. Use [ENVs](https://github.com/HTD-Health/cias-api/wiki/.env);
1. If you would like, you can run the app through the Docker. Rebuild the Docker system if you see in commit/PR changes:
   1. `db/schema.rb`;
   1. `db/migrate/`;
   1. `Gemfile`, `Gemfile.lock`.
1. Method convention. In:
   1. Serializers:
      1. array - use prefix `collect_`;
      1. value - use prefix `provide_`.
   1. Controllers:
      1. collection - use suffix `_scope`;
      1. object - user suffix `_load`.

### Branch
1. Get issue title without `b |`:
   * `text-to-speech (TTS) readjust logic`.
1. Execute on it `parameterize.underscore`:
   * `'text-to-speech (TTS) readjust logic'.parameterize.underscore` → `text_to_speech_tts_readjust_logic`.
1. Concat just issue ID with the result from point 2:
   * `280_text_to_speech_tts_readjust_logic`.
1. From `master` do `$ git checkout -b CIAS-280_text_to_speech_tts_readjust_logic`.

#### alter_payload_to_implement
This is a **special branch** where we hold commits with features which will be implemented in:
* next iteration;
* needed by other tasks;
* not ready now;
* placeholders;
* not in current task scope but it'll be helpful in another task.

###  PR
1. Title - concat ID issue with the title from Branch#1;
1. Body - use provided placeholder.


### Merging
1. Always squash unless PR contains a lot of features, then squash but to fewer commits;
1. Always rebase.

## helpers

### User in the console
`$ bundle exec rails c`

#### Create
```
u = User.new(email: 'me@new.com', first_name: 'me', last_name: 'new', password: 'azerty', roles: ['admin'])
u.confirm
u.save(validate: false)
```

#### Update
```
u = User.find_by(email: 'me@new.com')
u.password = 'azerty'
u.save(validate: false)
```

  
