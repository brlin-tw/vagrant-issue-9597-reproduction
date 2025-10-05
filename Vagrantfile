Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"
  config.vm.network "private_network", ip: "192.168.56.217"

  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "ping.yml"
    ansible.inventory_path = "inventory.yml"
    ansible.verbose = true
  end
end
