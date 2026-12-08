# Building Custom Docker Images — Learning Notes

## Overview

In this lab, I learned how to create custom Docker images using Dockerfiles instead of relying exclusively on prebuilt images.

I built three different images to understand how Docker handles software installation, image configuration, and container startup.

## What I Practiced

**1. Custom Kali Linux Image**

I created a Kali Linux image containing tools such as Nmap, SQLmap, Metasploit Framework, Bettercap, and Apache.

- Successfully built the image.
- Final image size: approximately 7.5 GB.
- Verified that security tools were available inside the container.
- Experimented with temporary containers and overriding default startup commands.

**2. Custom Ubuntu Image**

I built a separate Ubuntu-based image with Apache installed.

This helped me understand that different Dockerfiles can produce independent images with different purposes.

**3. Debian — ENTRYPOINT and CMD**

I created a simple Debian image to explore the relationship between `ENTRYPOINT` and `CMD`.

I learned that `ENTRYPOINT` defines the executable, while `CMD` can provide its default arguments. Arguments passed during container startup can override those defaults.

## Key Lessons Learned

- A Dockerfile is a recipe, not an image.
- `docker build` creates an image.
- `docker run` creates and starts a container.
- Multiple independent containers can share the same image.
- Changes made inside one container do not automatically affect other containers.
- Modifying a Dockerfile does not automatically update an existing image.
- Image tags can be used to distinguish different versions.
- `RUN` executes during image building, while `CMD` defines default startup behavior.

## Troubleshooting and Observations

During the Kali image build, I corrected a package name from `netcat traditional` to `netcat-traditional`.

Docker also reported a `JSONArgsRecommended` warning related to the shell form of `CMD`. The build completed successfully, but I learned why the exec form is generally preferable for signal handling.

The size difference between the minimal Kali base image and my custom image also highlighted how significantly dependencies can affect image size.

## Personal Takeaway

The most important lesson was understanding the relationship between a Dockerfile, an image, and a container.

Building images myself helped connect concepts I had previously practiced separately, especially container lifecycle management, process execution, and reproducible security environments.
