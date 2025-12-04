# Why is CAE necessary? 

Isn't `cURL/wget`, `scp/sshfs`, and `rclone/(open)rsync` sufficient?

  * CAE can handle more diverse data sources.
  * CAE can optimize data transfer for applications that use CTE.
  * CAE is like a puzzle. If you put puzzle pieces together correctly, you or AI can see a big picture.
  * CAE is about describing how you put data together.
  * Think CAE as [Octoparse](https://www.octoparse.com/) for scientists and scientific data.

# Where does CAE send data to?

  By default, CAE sends data to CTE (Content-Transfer-Engine).
  Thus, you need to have the running instance of CTE and
  write a CAE configuration file that points to the CTE.

# When should I run CAE? Does CTE call CAE for me (my application)?

  CAE can be run independently if the destination is not CTE.
  For example, you can specify S3 as CAE destination
  and your CTE app can read data from S3 later.

# What CTEs are available for CAE?

  * Hermes (default)
  * [Arrow](https://enpiar.com/arrow-site/docs/cpp/api/memory.html#_CPPv4N5arrow6BufferE)

# How can I generate OMNI file automatically using AI?

  * You can't generate it yet.
  
# Can I build `wrp` with g++-5.4.0?

No. g++-8.0 or above is necessary for `filesystem` header file.

# Why do I get `bad conversion` error?

The following error occurs when `nbytes` is bigger than 2147483647.

```
terminate called after throwing an instance of 'YAML::TypedBadConversion<int>'
  what():  yaml-cpp: error at line 12, column 8: bad conversion
Aborted (core dumped)
```