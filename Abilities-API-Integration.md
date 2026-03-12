Version 6.1.0+ introduced abstraction layers for integrating with the [WordPress Abilities API](https://make.wordpress.org/ai/2025/07/17/abilities-api/).

The Framework adds a mechanism for registering ability categories and abilities. In the future this will be expanded to support automatic REST API endpoints, CLI integrations, MCP adapter integrations, and more.

# Implementation

## Ability classes

Create a class (e.g. `GetPlan`) that implements `MakesAbilityContract`. This defines a public method `makeAbility() : Ability`. Build the ability object as desired, using the required parameters.

The `Ability` object parameters closely match the arguments expected by [`wp_register_ability()`](https://developer.wordpress.org/reference/functions/wp_register_ability/).

Example:

```php
use SkyVerge\WooCommerce\PluginFramework\v6_1_0\Abilities\Contracts\MakesAbilityContract;
use SkyVerge\WooCommerce\PluginFramework\v6_1_0\Abilities\DataObjects\Ability;
use SkyVerge\WooCommerce\PluginFramework\v6_1_0\Abilities\DataObjects\AbilityAnnotations;

class GetPlan implements MakesAbilityContract
{
	public function makeAbility() : Ability
	{
		return new Ability(
			'woocommerce-memberships/plans-get',
			__('Get Membership Plan', 'woocommerce-memberships'),
			__('Retrieves a membership plan by ID.', 'woocommerce-memberships'),
			'woocommerce-membership-plans',
			function (int $planId) {

				$plan = wc_memberships()->get_plans_instance()->get_membership_plan( $planId );

				if (! $plan) {
					return new WP_Error('plan_not_found', __('Plan not found.', 'woocommerce-memberships'));
				}

				return $plan;
			},
			function () {
				return current_user_can('manage_woocommerce');
			},
			[
				'type'        => 'integer',
				'description' => __('The membership plan ID.', 'woocommerce-memberships'),
				'required'    => true,
				'minimum'     => 1,
			],
			WC_Memberships_Membership_Plan::getJsonSchema(),
			new AbilityAnnotations(true, false, true),
			true
		);
	}
}
```

## Create a provider

Create a provider class that extends `AbstractAbilitiesProvider`.

- Abilities are defined in the `$abilities` property. Each item is the name of your ability class.
- Categories are defined via `getCategories()` method.

Example:

```php
use SkyVerge\WooCommerce\PluginFramework\v6_0_1\Abilities\AbstractAbilitiesProvider;
use SkyVerge\WooCommerce\PluginFramework\v6_0_1\Abilities\DataObjects\AbilityCategory;

class AbilitiesProvider extends AbstractAbilitiesProvider
{
    protected array $abilities = [
        Plsn\GetPlan::class,
    ];

    public function getCategories() : array
    {
        return [
            new AbilityCategory(
                'woocommerce-memberships',
                __( 'WooCommerce Memberships', 'woocommerce-memberships' ),
                __( 'Abilities related to WooCommerce Memberships.', 'woocommerce-memberships' ),
            ),
        ];
    }
}
```

## Implement `HasAbilitiesContract`

In the main plugin class file, update the class to implement `HasAbilitiesContract`. This will give you a `getAbilitiesProvider()` method to implement. Return an instance of your created provider.

```php
class WC_Memberships extends Framework\SV_WC_Plugin implements HasAbilitiesContract {
	public function getAbilitiesProvider() : AbilitiesProviderContract
	{
		return new \SkyVerge\WooCommerce\Memberships\Abilities\Provider($this);
	}
}