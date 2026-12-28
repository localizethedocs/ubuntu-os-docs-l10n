Topics: [How-to](../../../_tags/how-to.md) [System management](../../../_tags/system-management.md)

<a id="grub-configuration"></a>

# GRUB2 configuration

The `GRUB2` bootloader can be configured by making changes to the `/etc/default/grub` file. If you would first like more information, see our explanations [about GRUB2](../../../explanation/system-management/boot-process/about-grub2.md#about-grub2) and the [boot process](../../../explanation/system-management/boot-process/boot-process-overview.md#boot-process-overview).

To first check what is in the `/etc/default/grub` file, run the following command:

`user@host:~$ ``cat /etc/default/grub`

You can also check all the menu entries that are available for boot:

`user@host:~$ ``grep 'menuentry ' /etc/boot/grub.cfg`

Any menu entry returned by this command is available to boot. Depending on the time, you may have more than one entry.

## Further reading

Much more detailed information about GRUB2 configuration can be viewed using the command-line GNU manual:

`user@host:~$ ``info -f grub -n 'Simple configuration'`

Which is also available online in the official [GNU project documentation](https://www.gnu.org/software/grub/manual/grub/html_node/Simple-configuration.html).
