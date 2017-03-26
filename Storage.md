
// global.json
```js
{
    in_usage: []  // Array of hash values of directories in use
    global_times_played: 0  // How many hours of videos played using the app
}
```

// \<hash\>.json
```js
{  // Series specific data
    name: '',
    root_dir: '',
    no_of_episodes: 0,
    list_of_episodes: {
        1: <path_to_one>,
        2: <path_to_two>,
        ...
    },
    last_watched_index: 0
    date_added: '',
    hours_watched: ''
}