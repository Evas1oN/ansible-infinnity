# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.

servers = [
  { :hostname => "fedora", :memory => "1536", :cpus => "1" },
]

ssh_public_key = File.readlines("#{Dir.home}/.ssh/id_rsa.pub").first.strip

Vagrant.configure("2") do |config|
  config.vm.box_check_update = false
  config.vm.synced_folder '.', '/vagrant', disabled: true
  config.vm.provision 'shell', inline: "echo '#{ssh_public_key}' >> /home/vagrant/.ssh/authorized_keys", privileged: false

  servers.each_with_index do |item,index|
    config.vm.define item[:hostname] do |node|
      node.vm.box = "bento/fedora-40"
      node.vm.hostname = item[:hostname]
      node.vm.network :forwarded_port, guest: 22, host: "220#{index}", id: "ssh"
      node.vm.provider "virtualbox" do |vb|
        vb.cpus = item[:cpus]
        vb.memory = item[:memory]
      end
    end
  end
end
