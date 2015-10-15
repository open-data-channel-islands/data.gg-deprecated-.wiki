datatype: crime, tourism, employment, etc.  
dataset: punctuality (sailings), types (emissions), attendances (fire_and_rescue), etc.

rails g controller developers/<datatype> index

mkdir storage/gg/<datatype>

TODO: Add bit about routes.rb

Datasets should be space separated.  
rails g controller charts/<datatype> <dataset>

Datasets should be space separated.  
rails g controller api/v10/<datatype> <dataset>
