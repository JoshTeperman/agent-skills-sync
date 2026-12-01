---
name: ruby-style
description: Use when writing or reviewing Ruby files. Ruby style rules for state, module functions, arguments, and entity design.
paths: "**/*.rb"
---

# Ruby style

Apply these rules to Ruby code you write or review. Each rule says what to flag and how a check can enforce it.

## 1. Read state through `attr_reader`, not `@ivar`

Flag any `@ivar` read outside `initialize`. A misspelt reader raises `NoMethodError`. A misspelt ivar is silently `nil`.

```rb
# Bad
def find(drink) = @prices.find { |price| price.drink == drink }
# Good
private
attr_reader :prices
def find(drink) = prices.find { |price| price.drink == drink }
```

Enforced by: lint, an existing RuboCop cop or a grep.

## 2. Put module functions inside `class << self`, with `private` inside it

Flag `def self.` inside a `module`, `private_class_method`, and `extend self`. `extend self` also makes every method an instance method of anything that includes the module.

```rb
# Bad
module BalancesPresenter
  extend self
  def render(summaries) = ...
  private
  def money(amount) = ...
end
# Good
module BalancesPresenter
  class << self
    def render(summaries) = ...

    private

    def money(amount) = ...
  end
end
```

Enforced by: lint, an existing RuboCop cop or a grep.

## 3. Use at most one layer of manipulation per argument

One accessor (`hash['key']`) or one method on a value (`value.strip`) is fine. Flag chained calls, nested calls, or a block-taking call used as an argument, especially inside `map` and `each` blocks.

```rb
# Bad
JSON.parse(File.read(File.join(__dir__, 'fixtures', "#{name}.json")))
# Good
path = File.join(__dir__, 'fixtures', "#{name}.json")
json = File.read(path)
JSON.parse(json)
```

Enforced by: custom lint, an AST check for a send node whose argument is a send node with a receiver, or a block.

## 4. Add `# frozen_string_literal: true` only when the file needs it

Flag the comment in files that never build or mutate strings.

Enforced by: lint, an existing RuboCop cop or a grep.

## 5. Declare an object's shape when you combine sources

Build the object with a keyword-argument constructor (`Data`, `Struct`, or a class). Or build it from an explicit list of expected keys, such as a constant, or a `user_params` or `permit`-style method that extracts only the keys it wants. Flag clever Array methods such as `|` and `&` that assemble the result.

```rb
# Bad
(order_totals.keys | payment_totals.keys).map do |user|
  AccountSummary.new(user:, order_total: order_totals[user], payment_total: payment_totals[user])
end
# Good
users.map do |user|
  AccountSummary.new(user:, order_total: order_total(user), payment_total: payment_total(user))
end
```

Enforced by: review. A lint can flag the symptom, `|` or `&` on `.keys`.

## 6. Give each record type its own entity, and share behaviour through composition

Flag generic parser or record classes that every entity goes through, constructors that take source labels (`source: 'prices'`), and validation done as a side effect of casting. Each entity declares its keys, casts in `initialize`, and exposes `errors`. Shared helpers come from a mixin. A separate class does the labelling and collection.

```rb
# Bad
record = Record.parse_all(json, source: 'payments').first
Payment.new(user: record.string('user'), amount: record.money('amount'))
# Good
Payment = Data.define(:user, :amount) do
  include JsonRecord

  def self.from_json(attributes)
    new(user: attributes['user'], amount: attributes['amount'])
  end

  def initialize(user:, amount:)
    super(user: cast_name(user), amount: cast_money(amount))
  end

  def errors
    [name_error('user', user), money_error('amount', amount)].compact
  end
end
```

Enforced by: review. A lint can flag the symptom, a `source:` keyword argument to a constructor.
