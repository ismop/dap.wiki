To create experiment and generates water wave for it use following command in rails console:

```ruby
require 'experiment_generator'

gen = ExperimentGenerator.new(
        name: 'exp',
        from:  Time.new(2016, 9, 13, 11, 35),
        to: Time.new(2016, 9, 13, 11, 35) + 216.hours,
        steps: [
          WaveFunction.new(from: 0.12, to: 4, interval: 96.hours),
          WaveFunction.new(from: 4, to: 0, interval: 120.hours)
        ])

gen.call
```

If you just want to see what water wave will be generated turn on generator debug mode on:

```ruby
gen.debug = true
gen.call
```
