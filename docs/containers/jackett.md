---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag25713" onclick="CopyToClipboard('tag25713');return false;" class="tag-decoration">release</div><div id="tag9918" onclick="CopyToClipboard('tag9918');return false;" class="tag-decoration">release-223ae0f</div><div id="tag20795" onclick="CopyToClipboard('tag20795');return false;" class="tag-decoration">release-0.25.77</div><div id="tag17675" onclick="CopyToClipboard('tag17675');return false;" class="tag-decoration">release-v0</div><div id="tag5785" onclick="CopyToClipboard('tag5785');return false;" class="tag-decoration">release-v0.25</div><div id="tag11487" onclick="CopyToClipboard('tag11487');return false;" class="tag-decoration">release-v0.25.77</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/223ae0f7a136e34887b48b1e47ce0f471589a482" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/46877489346" target="_blank">2026-12-02 12:04:36</a></td></tr>
<tr><td><div id="tag13478" onclick="CopyToClipboard('tag13478');return false;" class="tag-decoration">testing</div><div id="tag19655" onclick="CopyToClipboard('tag19655');return false;" class="tag-decoration">testing-d255efd</div><div id="tag18702" onclick="CopyToClipboard('tag18702');return false;" class="tag-decoration">testing-0.25.72</div><div id="tag1307" onclick="CopyToClipboard('tag1307');return false;" class="tag-decoration">testing-v0</div><div id="tag23810" onclick="CopyToClipboard('tag23810');return false;" class="tag-decoration">testing-v0.25</div><div id="tag11360" onclick="CopyToClipboard('tag11360');return false;" class="tag-decoration">testing-v0.25.72</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/d255efd661aa9707d292a93dafa80b20e62b56e2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/46654793059" target="_blank">2026-12-01 13:17:32</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
