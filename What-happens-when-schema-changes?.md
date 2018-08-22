If it's a field addition
on graph at least,
it won't reflect.
```echo (string) $graph->getCommentsModerated();``` will give the default value.

you have to call the kernel manually
do it manually, for example:
```$graph->setCommentsModerated(false);```

then ```$graph->persist();```

to ensure it's in the database:

