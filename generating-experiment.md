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

## Experiment 10

```ruby
gen = ExperimentGenerator.new(
        name: 'Eksperyment 10', 
        from: Time.new(2017, 5, 11, 9, 0), 
        to: Time.new(2017, 5, 28, 9, 0), 
        steps: [
          WaveFunction.new(from: 0.0, to: 4.0, interval: 84.hours), 
          WaveFunction.new(from: 4.0, to: 4.0, interval: 24.hours), 
          WaveFunction.new(from: 4.0, to: 2.0, interval: 48.hours), 
          WaveFunction.new(from: 2.0, to: 2.0, interval: 12.hours), 
          WaveFunction.new(from: 2.0, to: 4.0, interval: 48.hours), 
          WaveFunction.new(from: 4.0, to: 4.0, interval: 72.hours), 
          WaveFunction.new(from: 4.0, to: 0.0, interval: 120.hours)
        ]
      )
```

## Experiment 11

```ruby
gen = ExperimentGenerator.new(
        name: 'Eksperyment 11', 
        from: Time.new(2017, 6, 22, 0, 0), 
        to: Time.new(2017, 6, 23, 0, 0), 
        steps: [
          WaveFunction.new(from: 0.0, to: 0.0, interval: 24.hours)
        ]
      )
```

## Experiment 12

```ruby
gen = ExperimentGenerator.new(
        name: 'Eksperyment 12', 
        from: Time.new(2017, 7, 11, 21, 0), 
        to: Time.new(2017, 7, 24, 21, 0), 
        steps: [
          WaveFunction.new(from: 0.0, to: 4.0, interval: 84.hours), 
          WaveFunction.new(from: 4.0, to: 4.0, interval: 123.hours), 
          WaveFunction.new(from: 4.0, to: 0.0, interval: 105.hours)
        ]
       )
```