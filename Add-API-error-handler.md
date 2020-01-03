### create `app/controllers/concerns/api_error_handling.rb`

```ruby
# frozen_string_literal: true

module ApiErrorHandling
  extend ActiveSupport::Concern

  included do
    # respond_to :json - you may need to add this if you are on rails 5 or below

    rescue_from ActiveRecord::RecordNotFound do |exception|
      Bugsnag.notify(exception)

      render json: {
        message: "#{exception.model} with id=#{exception.id} not found",
        code: 'not_found'
      }, status: :not_found
    end

    rescue_from ActiveRecord::RecordInvalid do |exception|
      Bugsnag.notify(exception)

      render json: {
        message: 'Validation Failed',
        errors: ValidationErrorsSerializer.new(exception.record).serialize
      }, status: :unprocessable_entity
    end

    rescue_from ActionController::ParameterMissing do |exception|
      Bugsnag.notify(exception)

      render json: {
        message: "Parameter missing: #{exception.param}",
        code: 'param_missing'
      }, status: :unprocessable_entity
    end

    rescue_from ActiveModel::UnknownAttributeError do |error|
      Bugsnag.notify(error)

      render json: {
        message: error.message,
        code: :unprocessable_entity
      }, status: :unprocessable_entity
    end
  end
end
```

- you can change Bugsnag with other error reporting tool if that's what you use in your project, but it's a good idea to report those errors somewhere

### include this file in your base API controller

```ruby
class Api::V1::BaseController < ActionController::API
  include ApiErrorHandling

  ...
end
```

### create `app/serializers/validation_errors_serializer.rb` class and add the following:

```ruby
# frozen_string_literal: true

class ValidationErrorsSerializer
  attr_reader :record

  def initialize(record)
    @record = record
  end

  def serialize
    record.errors.details.map do |field, details|
      details.map do |error_details|
        {
          resource: record.class.to_s,
          field: field.to_s,
          code: error_details[:error].to_s
        }
      end
    end.flatten
  end
end
```