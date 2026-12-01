---
name: rspec-style
description: Use when writing or reviewing RSpec spec files. RSpec rules for spec structure, setup, assertions, concerns, doubles, and integration specs.
paths: "spec/**/*_spec.rb"
---

# RSpec style

Apply these rules to specs you write or review. Each rule ends with how a check can enforce it: lint, script, custom lint, or review. A custom lint has no built-in cop. Start it as a `grep` line in CI, and turn it into a custom RuboCop cop if it proves useful.

[`rubocop-rspec.yml`](rubocop-rspec.yml) is a starting rubocop-rspec config for the lint rules. Its cop names come from rubocop-rspec 3.x. Check them against the installed version.

## Structure and ownership

1. **One spec file per source file, at the mirrored path.** Spec `lib/app/ledger.rb` in `spec/app/ledger_spec.rb`, so anyone can see that every class has coverage.
   - Enforced by: lint, `RSpec/SpecFilePathFormat`, and a script that lists `lib/**/*.rb` files with no matching `spec/**/*_spec.rb` and fails if any are missing.
2. **Spec a behaviour in the class that owns it.** A test that asserts a rule lives in the spec of the class that owns the rule, not in the first spec that exercised it. Value ranges for a shared helper belong in the helper's spec, not in every class that uses it.
   - Enforced by: review.
3. **Order each file by the class's public API.** Class methods come first (`describe '.load_all'`), then instance methods (`describe '#errors'`) in a sensible order.
   - Enforced by: review.
4. **Make the top-level `subject` the initialized object under test.** Give each method its own `describe '#method'` block. Inside that block, define a more descriptive subject when setup is complex, for example `subject(:errors) { validator.errors }`.
   ```rb
   # Bad
   subject { described_class.new(...).reconcile }

   describe '#reconcile' do
   # Good
   subject(:ledger) { described_class.new(...) }

   describe '#reconcile' do
   ```
   - Enforced by: lint, `RSpec/LeadingSubject` and `RSpec/NamedSubject` in part. Custom lint for "the subject is the instance", which flags a top-level `subject` whose block ends in a method call on `described_class.new`.

## Setup

1. **Set up tests with `let`, `let!`, `subject`, and `before`.** Don't define helper methods with `def` inside example groups.
   - Enforced by: custom lint, which flags `def` inside any `RSpec.describe` or `context` block in `spec/`.
2. **Put happy-path setup at the top of the file, and happy-path assertions at the top level of the `describe`.** Unhappy paths go in `context` blocks that each change one input from the happy path. Name each context for its condition, for example `context 'when the price list is invalid'`.
   - Enforced by: lint, `RSpec/ContextWording` with `when`, `with`, and `without` prefixes. Review for "changes one input".
3. **Prefer inline test data over fixture files** when only one spec uses the data and the spec already has enough setup. Use fixtures only for data that specs share.
   - Enforced by: review.
4. **When a context changes only part of the happy-path data, derive it from the parent `let`.** `let(:orders_json) { super().sub(...) }` shows exactly what differs.
   - Enforced by: review.

## Assertions

1. **Don't `rescue` in specs.** Assert errors with the matchers: `expect { ... }.to raise_error(SomeError, 'message')`, or `raise_error(SomeError) { |error| expect(error.errors).to eq [...] }`.
   - Enforced by: custom lint, which flags `rescue` anywhere under `spec/`.
2. **Group a table of inputs that share one assertion into one example with `aggregate_failures`.** Pass a failure message that names the input. Don't generate one example per input.
   - Enforced by: lint, `RSpec/MultipleExpectations`, which allows several expectations in an example tagged `:aggregate_failures` or wrapped in `aggregate_failures`. `RSpec/IteratedExpectation` flags `each { expect(...) }` in these tables, so disable it, or use the `all` matcher where one matcher fits.
3. **Don't generate examples with `each` loops.** When the same behaviour applies to several subjects or fields, use `shared_examples` with a parameter, for example `it_behaves_like 'a name attribute', :user`.
   - Enforced by: custom lint, which flags an `each` block that directly contains `it`, `context`, `describe`, or `it_behaves_like`.
4. **Don't keep trivial tests.** A test that only checks that an attribute reader returns its input, or that a method delegates, adds noise. Test behaviour.
   - Enforced by: review.
5. **Don't test for things that were removed or are deliberately absent.** Don't write "make sure X is not present" specs.
   - Enforced by: review.
6. **Don't use value-equality matchers as type checks.** `eq` on `Data` or `Struct` values compares fields with `==`, so `3 == BigDecimal('3')`, and a Float can equal a BigDecimal. When the type matters, as with money, assert it with `be_a(BigDecimal)`.
   - Enforced by: review.

## Concerns and mixins

1. **Spec a concern in its own file, against a real dummy host class.** Define the host in the spec file, outside `RSpec.describe`, with a name that can't clash with the app. Describe that class so `subject` and `is_expected.to` work.
   ```rb
   class DummyDataModel
     include App::AttributesHelper
   end

   RSpec.describe DummyDataModel do
     describe '#normalize_string' do
       it 'strips and downcases' do
         expect(subject.send(:normalize_string, ' Coach ')).to eq 'coach'
       end
     end
   end
   ```
   - Enforced by: review.
2. **Call private methods with `send`. Never make them `public` in a spec.** Making them public mutates the class and can change its behaviour.
   - Enforced by: custom lint, which flags `public`, `public_send(:public`, and `public_class_method` under `spec/`.
3. **Don't re-test a concern in the classes that include it.** Test only what makes each class different, such as which of its fields use which helper. Stub the concern if needed.
   - Enforced by: review.

## Doubles

1. **Don't use mocks or stubs in integration tests.** Unit tests stub their dependencies. A dependency's behaviour gets its own unit tests, and its caller's tests don't recreate it. Don't write tests that only check delegation.
   - Enforced by: review.
2. **Prefer `expect(...).to receive` over `allow(...).to receive`.** When an assertion depends on a single changing `let`, hoist the shared `expect` or `allow` into a `before` block.
   - Enforced by: lint, `RSpec/MessageSpies` with `EnforcedStyle: receive` and `RSpec/StubbedMock` in part.

## Integration specs

1. **Write one integration spec for the entry point, organised by mode.** Extend the existing describe block instead of adding a parallel one. Use a context for each mode: the happy path, happy-path variations, fail-fast errors, and collected errors.
   - Enforced by: review.
2. **Cover each flow and failure mode once. Don't test library edge cases,** such as every way `JSON.parse` can fail. Size the integration spec to the app's surface area. For a small app, that means a handful of contexts.
   - Enforced by: review.
3. **Keep provided or upstream tests unchanged,** apart from genuine fixes such as a wrong comment. Extend around them instead.
   - Enforced by: review.
