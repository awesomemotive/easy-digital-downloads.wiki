In Easy Digital Downloads 3.0, we are actively working to make admin side forms and inputs more semantic, accessible, and consistent. This page is added to the wiki to serve as a _proposed_ guideline for the recommended markup for standard inputs.

**Please note:**
1. These recommendations are for **EDD 3.0+**
2. This is still in development. At this time, we _do not_ recommend adoption by third parties, as the recommendations may change.
3. This is not intended to be a complete list at this time.

## Checkbox Inputs
```html
<div class="edd-form-group">
	<div class="edd-form-group__control">
		<input type="checkbox" name="edd-unlimited-downloads" id="edd_unlimited_downloads" class="edd-form-group__input" value="1"<?php checked( true, $unlimited, true ); ?>/>

		<label for="edd_unlimited_downloads">
		<?php esc_html_e( 'Unlimited Downloads', 'easy-digital-downloads' ); ?></label>
	</div>
</div>
```

## Number Inputs
```html
<div class="edd-form-group">
    <label for="quantity" class="edd-form-group__label screen-reader-text">
        <?php esc_html_e( 'Quantity', 'easy-digital-downloads' ); ?>
    </label>
    <div class="edd-form-group__control">
        <input type="number" class="edd-add-order-quantity edd-form-group__input" value="1" step="1" min="1" name="quantity" />
    </div>
</div>
```

## Radio Inputs
```html
<fieldset class="edd-form-group">
	<legend class="edd-form-group__label">
		<?php _e( 'Send email receipt to', 'easy-digital-downloads' ); ?>
	</legend>

	<?php foreach ( $all_emails as $key => $email ) : ?>
	<div class="edd-form-group__control is-radio">
		<input id="<?php echo rawurlencode( sanitize_email( $email ) ); ?>" class="edd-form-group__input" name="edd-order-resend-receipt-address" type="radio" value="<?php echo rawurlencode( sanitize_email( $email ) ); ?>" <?php checked( true, ( 'primary' === $key ) ); ?> />

		<label for="<?php echo rawurlencode( sanitize_email( $email ) ); ?>">
			<?php echo esc_attr( $email ); ?>
		</label>
	</div>
	<?php endforeach; ?>

	<p class="edd-form-group__help description">
		<?php echo esc_html( $help ); ?>
	</p>
</fieldset>
```

## Text Inputs
```html
<div class="edd-form-group">
	<label for="edd-new-customer-first-name" class="edd-form-group__label">
		<?php esc_html_e( 'First Name', 'easy-digital-downloads' ); ?>
    </label>
    <div class="edd-form-group__control">
        <input type="text" class="edd-form-group__input regular-text" name="edd-new-customer-first-name" id="edd-new-customer-first-name">
    </div>
</div>
```