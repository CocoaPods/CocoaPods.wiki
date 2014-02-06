Pod::Spec.new do |s|
  s.name         = 'DemoCCP'
  s.version      = '1.0'
  s.summary      = 'Demo Summary'
  s.author       = { 'KeyurP' => 'keyurp.spaceo@gmail.com' }
  s.source       = { :git => 'https://github.com/KeyurP/DemoInitiate.git', :tag => '1.0' }
  s.source_files = 'Source/*.{h,m}'
  s.dependency     ''
end