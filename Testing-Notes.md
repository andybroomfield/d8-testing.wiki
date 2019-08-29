Testing Notes
=============

Below is with vanilla Drupal composer project. The current BHCC D8 does not include the dev only dependencies such as PHPUnit, and will require some extra prep to prepare the repo to have these and not deploy them onto the production environment. Investigate Aqcuia Pipelines as these might be better suited to creating a build rather than committing the entire vendor directory. Note vanilla Aqcuia cloud does not include Composer or Drush.

Testing Process
===============

Follow the tutorial example on https://www.oliverdavies.uk/articles/writing-drupal-module-test-driven-development-tdd/, this is from the talk https://www.oliverdavies.uk/talks/tdd-test-driven-drupal/

- Use the PHPunit.xml from here : https://gist.github.com/opdavies/dc5f0cea46ccd349b34a9f3a463c14bb
- Create simplest output directory and make sure web server can have write access eg. /Users/Andy/tmp/simpletest/browser_output
- PHPunit / guzzle struggles with magic directory / custom domains set up on Macs. Have to set up a a custom vhost and hosts file entry eg. d8testing.test which allows the test examples to work.
- Create the module using the example code under docroot/modules/custom/tdd_bhcc (where I renamed tdd_dublin to tdd_bhcc, or to whichever name you prefer).
- Change use Drupal\Tests\BrowserTestBase\BrowserTestBase; to use Drupal\Tests\BrowserTestBase; as this is different in later versions of Drupal after this was released
- To run PHPUnit tests, cd into docroot, then run ../vendor/bin/phpunit -c core modules/custom/tdd_bhcc/tests

Hopefully, this will allow you to run the PHPUnit tests by following the example in the tutorial.

Experiments and Catches
=======================

With testOnlyPublishedPagesAreShown test, comment out following in /docroot/modules/custom/tdd_bhcc/config/install/views.views.pages.yml
````
	status:
          value: '1'
          table: node_field_data
          field: status
          plugin_id: boolean
          entity_type: node
          entity_field: status
          id: status
          expose:
            operator: ''
          group: 1
````
And then verify the show only published pages fails, as it will give the incorrect output array
````
1) Drupal\Tests\tdd_bhcc\Functional\PageListTest::testOnlyPublishedPagesAreShown
Failed asserting that two arrays are equal.
--- Expected
+++ Actual
@@ @@
 Array (
-    0 => 1
+    0 => '1'
+    1 => '3'
````

With testResultsAreOrderedAlphabetically, if you don't remove the date filter and just add the alphabetical one it is still possible for this test to pass. It's better to verify that the pages filter by alphabetical first, this can be done by changing the node creations to the following:
````
$this->drupalCreateNode(['title' => 'AAA', 'created' => '-60 days']);
$this->drupalCreateNode(['title' => 'DDD', 'created' => 'now']);
$this->drupalCreateNode(['title' => 'CCC', 'created' => '-20 days']);
$this->drupalCreateNode(['title' => 'BBB', 'created' => '-10 days']);
````
If you keep the date filter in (need to swap the sort order in the view) then you can add another test to verify when they have the same title, its possible to check they are in the same date order:
````
  public function testResultsAreOrderedByDateWhenSameTitle() {

    // Given I have multiple nodes with Same titles.
    // With created at different dates
    $this->drupalCreateNode(['title' => 'Same Title', 'created' => '-60 days']);
    $this->drupalCreateNode(['title' => 'Same Title', 'created' => 'now']);
    $this->drupalCreateNode(['title' => 'Same Title', 'created' => '-10 days']);
    $this->drupalCreateNode(['title' => 'Same Title', 'created' => '-20 days']);

    // When I view the pages list.
    $nids = array_column(views_get_view_result('pages'), 'nid');

    // Then I should see pages in the correct (date) order.
    $this->assertEquals([2, 3, 4, 1], $nids);

  }
````

Changing the content type

Its possible to have a different node type than basic page to run these tests. Create and export the content type into modules config/install. You have to remove dependency on menu-ui (if generated) and third party settings, by removing that part from the generated config file.
(Remove below)
````
dependencies:
  module:
    - menu_ui
third_party_settings:
  menu_ui:
    available_menus: {  }
    parent: ''
````

Test for a taxonomy term view argument

Requires the vocabulary be exported in config as a dependency of the view.
This also means exporting field.field.node.tdd_bhcc.field_bhcc_tags.yml, field.storage.node.field_bhcc_tags.yml, taxonomy.vocabulary.tdd_bhcc_tags.yml into module config install.
Drupal 8 does not include the views argument term name converted to term ID, so set the view up to just use the term id. Create taxonomy terms using the following example code:
````
use Drupal\taxonomy\Entity\Term;
````
````
    Term::create(['name' => 'AAA', 'vid' => 'tdd_bhcc_tags'])->save(); // TermID : 1
    Term::create(['name' => 'BBB', 'vid' => 'tdd_bhcc_tags'])->save(); // TermID : 2
    Term::create(['name' => 'CCC', 'vid' => 'tdd_bhcc_tags'])->save(); // TermID : 3
````
Assign the field using the term ID
````
'field_bhcc_tags' => 1
````
Then to test the view, send the term ID as the view argument (just as int for now as array version causes errors).
````
$viewResult = views_get_view_result('tdd_bhcc_view', 'default', 2);
````